# Research: sources/bpf-next/fs/Kconfig

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/Kconfig`
- Purpose: top-level filesystem configuration menu, pulling in core FS feature toggles and per-filesystem Kconfig trees.
- Dependencies/integration: relevant here because it sources `fs/9p/Kconfig` and `fs/adfs/Kconfig`, and defines shared knobs like `FS_POSIX_ACL`, `FILE_LOCKING`, and `NETFS_SUPPORT` dependencies that 9P uses. Study note: many 9P behaviors in code map directly to symbols defined or selected here.
