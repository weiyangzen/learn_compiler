# Research: sources/bpf-next/arch/openrisc/include/asm/serial.h

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/openrisc/include/asm/serial.h`
- Purpose: arch override for early serial baud computation.
- Important symbols: `BASE_BAUD` derives from `cpuinfo_or1k[smp_processor_id()].clock_frequency / 16`.
- Dependencies/integration: used by generic 8250 early console path; depends on CPU clock already populated in `cpuinfo_or1k`.
- Risks/study notes: wrong DT clock frequency breaks early console timing; SMP access uses current CPU clock, so per-CPU heterogeneity would matter.
