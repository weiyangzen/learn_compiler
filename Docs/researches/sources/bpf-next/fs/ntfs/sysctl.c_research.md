# Research: sources/bpf-next/fs/ntfs/sysctl.c

Source group: `group-003634-2753a7da9c9d`
Grouped report: `Docs/researches/groups/group-003634-2753a7da9c9d_research.md`

## `sources/bpf-next/fs/ntfs/sysctl.c`
- Purpose: debug-only sysctl registration for the legacy NTFS driver.
- Important symbols/config:
  - Built only under `DEBUG` and `CONFIG_SYSCTL`.
  - Exposes `/proc/sys/fs/ntfs/ntfs-debug` backed by `debug_msgs`.
  - Entry point is `ntfs_sysctl(int add)`.
- Dependencies/integration:
  - Depends on `sysctl.h`/`proc_fs.h` kernel sysctl APIs and the driver’s `debug.h`.
  - Called from `init_ntfs_fs()` / `exit_ntfs_fs()` in `super.c`.
- Risks:
  - Minimal runtime risk; feature disappears entirely in non-debug or no-sysctl builds.
- Study notes:
  - This file is purely optional diagnostics plumbing, not functional filesystem logic.
