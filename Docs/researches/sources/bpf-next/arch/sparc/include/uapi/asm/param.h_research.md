# Research: sources/bpf-next/arch/sparc/include/uapi/asm/param.h

Source group: `group-000887-c8f8e8cfa813`
Grouped report: `Docs/researches/groups/group-000887-c8f8e8cfa813_research.md`

## `sources/bpf-next/arch/sparc/include/uapi/asm/param.h`
Purpose: set SPARC executable page size before importing generic parameters. Important symbols/config: `EXEC_PAGESIZE 8192`. Integration/risk/study: this leaks directly into userspace ABI expectations.
