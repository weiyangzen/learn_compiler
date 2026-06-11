# Research: sources/bpf-next/arch/mips/include/asm/mach-ralink/mt7621/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/mt7621/cpu-feature-overrides.h`
Purpose: MT7621 CPU feature profile. It enables MIPS32r2, DSP, MT, userlocal, and disables dcache aliases/vtag icache/rixi/tlbinv, integrating kernel code with the dual-core MT7621 CPU behavior. Risks/study: compared with MT7620, this header adds `cpu_has_mipsmt` and `cpu_has_userlocal`.
