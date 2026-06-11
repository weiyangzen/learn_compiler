# Research: sources/bpf-next/fs/ntfs/super.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs/super.c`
- Purpose: main superblock/mount lifecycle for the legacy `fs/ntfs` driver: parse mount options, validate boot sector, initialize `struct ntfs_volume`, open critical metadata files, expose `super_operations`, and tear the volume down cleanly.
- Important symbols/config:
  - Mount option parsing via `ntfs_parameters[]`, `ntfs_parse_param()`, and `ntfs_reconfigure()`.
  - Error policy enums `ON_ERRORS_*`, propagated through `vol->on_errors` and `ntfs_handle_error()`.
  - Global/shared state: `default_upcase`, `ntfs_nr_upcase_users`, `ntfs_wq`, slab caches, `DEFINE_MUTEX(ntfs_lock)`.
  - Mount path centers on `read_ntfs_boot_sector()`, `parse_ntfs_boot_sector()`, `ntfs_setup_allocators()`, `load_system_files()`, `ntfs_fill_super()`.
- Dependencies/integration:
  - Heavy dependency on NTFS metadata helpers from `logfile.h`, `quota.h`, `index.h`, `ea.h`, `volume.h`, plus VFS/block-layer APIs.
  - Integrates boot-sector parsing with later inode-based metadata loading (`$MFT`, `$MFTMirr`, `$Bitmap`, `$Volume`, `$LogFile`, `$Secure`, `$Extend`, `$Quota`).
  - Uses a workqueue (`precalc_free_clusters`) to populate free-cluster accounting asynchronously after mount.
- Risks:
  - Error handling is highly stateful with long unwind paths; correctness depends on precise `iput()`/`kvfree()` sequencing.
  - Remount and shutdown behavior depends on NTFS volume flags, logfile cleanup, and Windows hibernation detection; bad metadata can force read-only mode or `NVolErrors`.
  - Free-space accounting is eventually initialized in background, so callers wait on `free_waitq` until `NVolFreeClusterKnown`.
- Study notes:
  - Read `ntfs_fill_super()` first, then `load_system_files()`, then the helpers for boot-sector parsing and cleanup.
  - Distinguish legacy `fs/ntfs` behavior here from the newer `fs/ntfs3` driver; both coexist in this subset but have different architectures.
