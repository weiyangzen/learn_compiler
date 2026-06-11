# Research: sources/bpf-next/arch/sparc/prom/mp.c

Source group: `group-000896-9303d1489d89`
Grouped report: `Docs/researches/groups/group-000896-9303d1489d89_research.md`

## `sources/bpf-next/arch/sparc/prom/mp.c`
Purpose: sparc32 PROM multiprocessor bootstrap helper. Important symbol: `prom_startcpu()`, which only supports PROM_V3 `v3_cpustart`. Dependencies/integration: wraps ROM-vector MP start call under `prom_lock`; used by SPARC32 SMP bringup. Risks/study notes: UP/older-PROM cases return `-1`, and the code comments admit return semantics are not well understood.
