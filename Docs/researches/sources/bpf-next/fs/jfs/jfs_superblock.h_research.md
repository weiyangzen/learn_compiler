# Research: sources/bpf-next/fs/jfs/jfs_superblock.h

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_superblock.h`
- Purpose: defines the on-disk aggregate superblock and exports mount/superblock-related interfaces plus global kernel threads used by JFS.
- Important symbols/configuration: `JFS_MAGIC`, `JFS_VERSION`, `struct jfs_superblock` fields for geometry, flags/state, inline log locations, fsck workspace, UUIDs/labels, and mount-time journal identity (`s_logdev`, `s_logserial`, `s_loguuid`).
- Dependencies/integration: referenced by mount, unmount, and log-init code; `jfsIOthread` and `jfsSyncThread` declared here are consumed by log-buffer redrive and transaction-pressure flushing paths.
- Risks/study notes: this is on-disk ABI, so field sizes/order/endian annotations matter; it also encodes both inline-log and external-log configurations, which downstream code branches on heavily.
