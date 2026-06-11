# Research: sources/bpf-next/arch/mips/include/asm/mach-loongson64/cpucfg-emul.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-loongson64/cpucfg-emul.h`
Purpose: optional CPUCFG emulation layer for older Loongson3 cores. It declares `loongson3_cpucfg_synthesize_data()`, enable/read helpers, and synthesizes `LOONGSON_CFG*` values from `struct cpuinfo_mips`, integrating newer CPUCFG consumers with hardware that lacks native support. Risks/study: only CFG0-3 are meaningfully synthesized; higher selects return `0` by design.
