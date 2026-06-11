# Research: sources/bpf-next/arch/parisc/Kconfig

Source group: `group-000800-815a9778de89`
Grouped report: `Docs/researches/groups/group-000800-815a9778de89_research.md`

## `sources/bpf-next/arch/parisc/Kconfig`
- Purpose: PA-RISC architecture configuration matrix.
- Important symbols: massive set of `select`s and core arch booleans (`PARISC`, `CPU_BIG_ENDIAN`, `MMU`, `PGTABLE_LEVELS`, CPU choices, page-size choices, SMP options).
- Dependencies/integration: drives build features for PA-RISC, not OpenRISC.
- Risks/study notes: manifest spillover only. Still useful as contrast: many capability selects (`HAVE_EBPF_JIT`, `TRACE_IRQFLAGS_SUPPORT`, dynamic ftrace) show what a mature arch advertises.
