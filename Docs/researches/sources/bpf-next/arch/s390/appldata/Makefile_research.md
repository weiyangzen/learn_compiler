# Research: sources/bpf-next/arch/s390/appldata/Makefile

Source group: `group-000862-b2ed0ad70b80`
Grouped report: `Docs/researches/groups/group-000862-b2ed0ad70b80_research.md`

## `sources/bpf-next/arch/s390/appldata/Makefile`
- Purpose: build rules for the Linux-z/VM Monitor Stream modules.
- Important symbols/config: `appldata_base.o` under `CONFIG_APPLDATA_BASE`; optional memory, OS, and network-statistics modules under their respective configs.
- Dependencies: the individual modules consume the exported base infrastructure from `appldata_base.c`.
- Integration/risk/study notes: simple aggregation file; the base module is the common runtime dependency for all others.
