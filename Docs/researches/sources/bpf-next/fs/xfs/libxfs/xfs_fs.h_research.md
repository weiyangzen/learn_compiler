# Research: sources/bpf-next/fs/xfs/libxfs/xfs_fs.h

Source group: `group-003689-63f531ee350c`
Grouped report: `Docs/researches/groups/group-003689-63f531ee350c_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_fs.h`
- Purpose: exported/user-facing XFS ioctl and fs-ops API definitions. It describes the structures and flags used across admin/query ioctls, bulkstat, scrub, geometry reporting, exchange-range, getparents, health monitor, and media verification.
- Important symbols/configuration: `getbmap` / `getbmapx`, `xfs_fsop_geom{_v1,_v4,}`, `xfs_bulkstat`, `xfs_inumbers`, `xfs_scrub_metadata`, scrub flags/types (`XFS_SCRUB_TYPE_*`, `XFS_SCRUB_OFLAG_*`), `xfs_exchange_range`, `xfs_commit_range`, `xfs_getparents`, `xfs_health_monitor_event`, `xfs_verify_media`, and the large block of `XFS_IOC_*` command numbers.
- Dependencies: depends on Linux ioctl encoding macros, generic FS ioctls (`FS_IOC_*`), `FMR_OWNER`/`FMR_OWN_*`, and kernel scalar typedefs. Many flags mirror on-disk feature/health concepts from `xfs_format.h` and `xfs_health.h`.
- Integration role: this is the boundary between internal XFS state and userspace tooling. Geometry flags expose superblock capabilities; health/scrub/bulkstat structs surface data maintained by online repair, inode allocation, and per-AG health accounting.
- Risks: binary compatibility is strict. Several structs preserve old layouts and add newer v5-safe replacements (`xfs_bulkstat`, `xfs_inumbers`). Reserved/padding fields must stay zeroed. There are overlapping semantic flags between old and new interfaces, so translation bugs can silently break tools.
- Study notes: map these structs to the corresponding internal producers: `xfs_fsop_geom*` to mount/sb state, `bulkstat` to inode core reporting, scrub enums to health/scrub handlers, and health-monitor payload unions to `xfs_health.h` sickness masks.
