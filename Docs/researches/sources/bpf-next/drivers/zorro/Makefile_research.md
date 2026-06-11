# Research: sources/bpf-next/drivers/zorro/Makefile

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/drivers/zorro/Makefile`
- Purpose: builds Zorro bus support, optional procfs support, and optional generated device-name tables.
- Dependencies/integration: `names.o` depends on generated `devlist.h`, which is produced by host tool `gen-devlist` from `zorro.ids`. Study note: this is a classic kernel host-build pipeline where build-time data generation feeds init-time tables.
