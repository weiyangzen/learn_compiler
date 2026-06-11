# Research: sources/bpf-next/include/linux/ramfs.h

Source group: `group-003805-3c762ffb6997`
Grouped report: `Docs/researches/groups/group-003805-3c762ffb6997_research.md`

## `sources/bpf-next/include/linux/ramfs.h`
Internal ramfs declarations for inode creation, mount-context setup, teardown, parameter parsing, and file/vm ops exposure. The main configuration split is `ramfs_nommu_expand_for_mapping()`, which is a stub under `CONFIG_MMU` and an extern on NOMMU; study should focus on its role as an internal filesystem plumbing header rather than a public ABI.
