# Research: sources/bpf-next/fs/xfs/xfs_mount.c

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_mount.c`
Purpose: primary mount/unmount lifecycle implementation plus several mount-wide resource/accounting helpers.

Important symbols/configuration:
- UUID uniqueness tracking: `xfs_uuid_mount`, `xfs_uuid_unmount`, global xarray/mutex.
- Superblock ingest: `xfs_readsb`, `xfs_sb_validate_fsb_count`, feature initialization, quiet vs loud verifier choice.
- Geometry/setup: `xfs_validate_new_dalign`, `xfs_update_alignment`, `xfs_mount_setup_inode_geom`, btree maxlevel calculators.
- Mount orchestration: `xfs_mountfs` performs setup, log mount/recovery, inode initialization, quota bring-up, zone/realtime setup, reserve pools, atomic write limit setup.
- Unmount orchestration: `xfs_unmountfs`, `xfs_unmount_flush_inodes`, `xfs_unmount_check`.
- Global counters/state: `xfs_check_summary_counts`, `xfs_dec_freecounter`, `xfs_add_freecounter`, `xfs_set_max_atomic_write_opt`, incompat log feature add/clear helpers.

Dependencies/integration:
- This is the integration hub for log recovery, quota, rt devices, per-AG structures, inodegc, background GC, scrub stats, sysfs, zoned mode, and superblock persistence.
- It relies heavily on `struct xfs_mount` state from `xfs_mount.h`.

Risks:
- Error unwinding in `xfs_mountfs` is long and order-sensitive; partial initialization states matter.
- Mount-time mutation of superblock fields/features must stay consistent with both in-core and on-disk representations.
- Free-space accounting mixes percpu counters, reserve pools, and “unavailable” metadata space; ENOSPC edge behavior is intentionally conservative.
- Read-only mounts still do recovery, then transition to fully clean read-only state later.

Study notes:
- Read `xfs_mountfs` as a staged pipeline: superblock/geometry -> devices/perag -> log recovery -> root/rt/quota -> finish recovery -> reserve pools.
- The atomic write limit code is more than option parsing; it enforces reflink/device/group-size constraints and reservation feasibility.
