# Research: sources/bpf-next/fs/gfs2/Kconfig

Source group: `group-003587-5c58269d2986`
Grouped report: `Docs/researches/groups/group-003587-5c58269d2986_research.md`

## `sources/bpf-next/fs/gfs2/Kconfig`
- Purpose: declares GFS2 build-time configuration and optional DLM locking support.
- Important symbols/config: `CONFIG_GFS2_FS` selects `BUFFER_HEAD`, `FS_POSIX_ACL`, `CRC32`, `QUOTACTL`, `FS_IOMAP`; `CONFIG_GFS2_FS_LOCKING_DLM` depends on networking, configfs/sysfs, and `DLM`.
- Dependencies/integration: shows GFS2 spans ACLs, quota, iomap, and optional distributed locking infrastructure.
- Risks: build/feature availability is config-driven; clustered locking is explicitly optional but required for cluster deployments.
- Study notes: the help text distinguishes built-in “nolock” support from DLM-backed clustered mode.
