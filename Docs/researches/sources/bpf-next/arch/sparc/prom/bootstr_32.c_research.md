# Research: sources/bpf-next/arch/sparc/prom/bootstr_32.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/bootstr_32.c`
Purpose: fetch and cache boot arguments from 32-bit PROM interfaces. Important symbols: static `barg_buf`, `fetched`, `prom_getbootargs()`. Dependencies/integration: branches on `prom_vers`; PROM_V0 walks argv-style bootargs, PROM_V2/V3 reads the direct bootargs string. Risks/study notes: V0 handling concatenates with manual length control; result is cached because later boot code may patch args.
