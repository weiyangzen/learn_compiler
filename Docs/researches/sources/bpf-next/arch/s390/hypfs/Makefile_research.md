# Research: sources/bpf-next/arch/s390/hypfs/Makefile

Source group: `group-000863-f43c2e81d8e3`
Grouped report: `Docs/researches/groups/group-000863-f43c2e81d8e3_research.md`

## `sources/bpf-next/arch/s390/hypfs/Makefile`
- Purpose: build map for s390 hypervisor filesystem support and optional filesystem frontends.
- Important symbols/configuration: `CONFIG_S390_HYPFS` builds debugfs/diag/vm/sprp pieces; `CONFIG_S390_HYPFS_FS` adds diag/vm filesystem population and inode support.
- Dependencies/integration: separates debugfs collection from hypfs filesystem exposure.
- Risks/study notes: init sequencing across these objects matters; most runtime glue is in `hypfs_dbfs.c`.
