# Research: sources/bpf-next/fs/xfs/xfs_verify_media.c

Source group: `group-003709-5b9a51bf9b2c`
Grouped report: `Docs/researches/groups/group-003709-5b9a51bf9b2c_research.md`

## `sources/bpf-next/fs/xfs/xfs_verify_media.c`
- Purpose: ioctl backend to verify raw media by issuing reads across a requested device range and optionally reporting data loss through healthmon/fsnotify-style paths.
- Important symbols: `xfs_verify_media`, `xfs_verify_media_error`, `xfs_verify_report_losses`, `xfs_verify_report_data_lost`, `xfs_verify_iosize`, `xfs_verify_alloc_folio`, public entry `xfs_ioc_verify_media`.
- Dependencies/config: depends on `struct xfs_verify_media` UAPI, BIO/folio/block-layer APIs, health monitoring, reverse-mapping btrees, transaction allocation for rmap walks, and `fserror_report_data_lost`. Works across data/log/rt devices.
- Integration role: operational tooling path, not normal metadata update path. It converts raw media verification failures into XFS-specific health reports and, when rmap exists, identifies impacted files or marks metadata owners sick.
- Risks: error handling intentionally treats some BIO statuses as data-loss indicators and ignores others as transient; range alignment and end-of-device clamping are strict; loss reporting only covers rmap-capable filesystems and depends on best-effort inode lookups.
- Study notes: note the three ranges tracked in `xfs_verify_media` comments. The code updates `me_start_daddr` progressively so callers can resume long scans.
