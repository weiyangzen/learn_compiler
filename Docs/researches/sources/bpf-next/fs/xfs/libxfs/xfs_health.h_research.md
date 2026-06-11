# Research: sources/bpf-next/fs/xfs/libxfs/xfs_health.h

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_health.h`
- Purpose: in-core health/sickness taxonomy and API surface. It defines what “checked” and “sick” mean for filesystem-wide, AG/RT-group, and inode metadata.
- Important symbols/configuration: sickness bitmasks for FS/AG/RT-group/inode (`XFS_SICK_*`), grouped masks (`PRIMARY`, `SECONDARY`, `INDIRECT`, `ALL`), mutation/query APIs (`xfs_*_mark_sick/corrupt/healthy`, `xfs_*_measure_sickness`), convenience predicates (`xfs_fs_is_healthy`, `xfs_group_has_sickness`, etc.), geometry/bulkstat export helpers, and health-monitor mapping helpers.
- Dependencies: forward-declares mount/perag/inode/btree/da types and ties directly to userspace-facing reporting structs from `xfs_fs.h`.
- Integration role: verification and scrub code mark sickness; geometry/bulkstat/ioctl code exports that state; runtime error handlers can flag indirect or unchecked corruption. `xfs_ialloc*` uses this to mark AG/inobt/AGI corruption paths.
- Risks: semantics are subtle. “sick but unchecked” is allowed and means runtime evidence without a full scrub. Secondary/indirect masks must not be confused with root-cause metadata. Callers must update the correct domain or user-visible health becomes misleading.
- Study notes: the comments are important: health is not only corruption, but also provenance of evidence. This is the conceptual bridge between low-level verifier failures and admin-visible scrub/health outputs.
