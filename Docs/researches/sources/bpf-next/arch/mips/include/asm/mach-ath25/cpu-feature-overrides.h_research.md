# Research: sources/bpf-next/arch/mips/include/asm/mach-ath25/cpu-feature-overrides.h

Source group: `group-000773-2d9c738f69f9`
Grouped report: `Docs/researches/groups/group-000773-2d9c738f69f9_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ath25/cpu-feature-overrides.h`
ATH25 SoC-specific CPU feature override table. It hardcodes capabilities for AR531x/AR231x MIPS 4Kc/4KEc cores, with a notable `CONFIG_SOC_AR5312` split disabling `cpu_has_llsc` for affected revisions. There are no runtime dependencies; integration role is compile-time specialization of generic MIPS code paths. Study note: this file is where arch-wide code learns that these SoCs are 32-bit, no-FPU, mostly MIPS32r1/r2 class cores.
