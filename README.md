# Proxmox Backup Server Docker

A Compose-based deployment template for Proxmox Backup Server (PBS) using the third-party `fastiuk/proxmox-backup-server` image. It is not an official Proxmox installation method or a deployment supported by Proxmox Server Solutions GmbH. For production systems, review Proxmox's supported installation guidance and the image maintainer's current documentation before use.

The image tag is pinned to `4.2.9-1`, matching the running deployment from which this portable template was prepared. Review the upstream project and image metadata before upgrading.

## What is included

- `compose.yaml` â PBS service, restricted capabilities, local secret mount, persistent state mounts, and datastore bind mount.
- `.env.example` â host-specific values that must be reviewed before startup.
- `.gitignore` and `.dockerignore` â exclude credentials, PBS state, datastore content, and backup artifacts.
- `systemd/pbs-compose.service.example` â optional user-service template that refuses to start unless the expected filesystem and existing datastore chunk directory are present.
- `LICENSE` â applies only to original files in this repository that the copyright holder is entitled to license.

No backup archives, datastore chunks, PBS state/configuration, passwords, certificates, or host-specific paths are included.

## Requirements

- Linux host with Docker Engine and Docker Compose.
- A host architecture and page size supported by the selected third-party image.
- A mounted filesystem dedicated to the PBS datastore, with adequate free space.
- A protected local file containing the PBS administrator password.

The image is based on packages from the official Proxmox repository, but running PBS in Docker remains a community deployment. Check the image publisher's documentation for supported capabilities, volumes, architecture, and release status.

## Configure

1. Copy the example file and edit it:

   ```sh
   cp .env.example .env
   ```

2. Set `PBS_DATASTORE_PATH` to the **existing datastore directory** on the mounted filesystem. Do not leave it empty or use the example path. Keep `PBS_BIND_ADDRESS=127.0.0.1` for local-only access; for PVE access from another machine, bind only to a trusted LAN address and restrict the network path.

3. Set `PBS_ADMIN_PASSWORD_FILE` to a protected local file. Create it using a secure masked credential-entry method; never put the password in chat, shell command arguments, `.env`, logs, or Git. Restrict its permissions to the service owner (for example, mode `0600`). The `secrets/` directory and the default password-file name are ignored by Git.

4. Create only the local state directories:

   ```sh
   mkdir -p etc lib logs
   ```

   Do not create or populate the datastore as part of this step.

## Protect the datastore mount

PBS backup data is stored under the host path mounted at `/backups`. A Docker bind mount can point at an empty mountpoint if the filesystem is not mounted yet. This can make PBS see the wrong directory and risks writing to the host root filesystem.

Before starting, verify that the datastore filesystem is mounted and the expected existing chunk directory is present. Replace the example paths with the paths from your `.env`:

```sh
mountpoint -q /path/to/filesystem-mount
test -d /path/to/datastore/.chunks
```

Both commands must succeed. The optional systemd user-service template repeats these checks at startup; edit its working directory and mount/datastore paths before enabling it. The Compose service deliberately has `restart: "no"` so Docker cannot bypass the mount preflight during daemon startup.

If the datastore path or `.chunks` directory is missing unexpectedly, stop and investigate the filesystem mount. Do **not** create a replacement `.chunks` directory or initialize a new datastore on that path. Only create a datastore after independently verifying that the intended path is mounted and empty.

## Start and inspect

After `.env`, the password file, and all host paths are configured and the datastore checks succeed:

```sh
docker compose config --quiet
docker compose up -d
docker compose ps
docker compose logs --tail=100 pbs
```

The web interface listens on the configured host address and port (default `127.0.0.1:8007`). Use HTTPS. Do not expose port 8007 directly to the public internet.

To stop the service without deleting host data:

```sh
docker compose stop pbs
```

State and datastore paths are bind mounts. Removing the container does not remove those host directories. Never remove the datastore as a cleanup step unless you intentionally mean to delete all backups.

## Backup data and licensing

Backup archives and PBS datastore chunks are private user data and must never be committed or uploaded. The PolyForm Noncommercial License 1.0.0 in this repository covers only original repository material that its copyright holder has the right to license. PBS, the third-party container image, its packages, and any backup data are governed separately by their respective terms and licenses.

The image source is [fastiuk/proxmox-backup-server-docker](https://github.com/fastiuk/proxmox-backup-server-docker). Consult that upstream project for its current README, Compose guidance, release information, and support status.
