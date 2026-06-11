# Research: sources/bpf-next/fs/xfs/Kconfig

Source group: `group-003683-48a34189c614`
Grouped report: `Docs/researches/groups/group-003683-48a34189c614_research.md`

## `sources/bpf-next/fs/xfs/Kconfig`
- Purpose: build-time feature matrix for XFS.
- Important configuration: `XFS_FS` enables the filesystem; `XFS_SUPPORT_V4` and `XFS_SUPPORT_ASCII_CI` keep deprecated on-disk formats alive; `XFS_QUOTA`, `XFS_POSIX_ACL`, and `XFS_RT` gate major feature areas; `XFS_ONLINE_SCRUB` and `XFS_ONLINE_REPAIR` enable live metadata checking/repair; `XFS_WARN`, `XFS_DEBUG`, `XFS_DEBUG_EXPENSIVE`, `XFS_ASSERT_FATAL` control diagnostic behavior.
- Dependencies: selects core infrastructure such as `EXPORTFS`, `CRC32`, `FS_IOMAP`, `QUOTACTL`, `FS_POSIX_ACL`, and jump-label support for some internal knobs.
- Integration role: these symbols directly shape the object list in the XFS `Makefile` and alter runtime assumptions in the implementation, especially around deprecated-format support, realtime/zoned support, scrub/repair, and debug verification paths.
- Risks: deprecation toggles materially change supported on-disk formats; disabling `XFS_RT` removes required zoned-device support; debug options can radically alter behavior/performance; help text documents long-term removal timelines, which matters for downstream compatibility planning.
- Study notes: read this together with `fs/xfs/Makefile` to see which subsystems compile under each symbol.
