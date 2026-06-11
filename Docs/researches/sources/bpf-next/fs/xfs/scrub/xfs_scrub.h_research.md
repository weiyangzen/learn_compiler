# Research: sources/bpf-next/fs/xfs/scrub/xfs_scrub.h

Source group: `group-003699-f119a1190e01`
Grouped report: `Docs/researches/groups/group-003699-f119a1190e01_research.md`

## `sources/bpf-next/fs/xfs/scrub/xfs_scrub.h`
- Purpose: compile-time gate for XFS online scrub ioctls.
- Important symbols: `xfs_ioc_scrub_metadata`, `xfs_ioc_scrubv_metadata`; when `CONFIG_XFS_ONLINE_SCRUB` is off they become `-ENOTTY` stubs.
- Dependencies: Kconfig symbol `CONFIG_XFS_ONLINE_SCRUB`.
- Integration role: keeps ioctl call sites buildable regardless of scrub support.
- Risks: callers must treat `-ENOTTY` as feature absence, not operational failure.
- Study notes: this header is purely configuration glue; no scrub mechanics are here.
