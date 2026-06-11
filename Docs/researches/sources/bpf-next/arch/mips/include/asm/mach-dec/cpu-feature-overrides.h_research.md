# Research: sources/bpf-next/arch/mips/include/asm/mach-dec/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-dec/cpu-feature-overrides.h`
Purpose: DECstation CPU feature matrix for both R3000 and R4x00 configurations. It sets a broad generic baseline then refines cache/LLSC/line-size/ISA details under `CONFIG_CPU_R3000` or `CONFIG_CPU_R4X00`; integration role is compile-time steering of generic kernel subsystems. Risks/study: mixed conditional blocks mean build config, not runtime probing, chooses the model.
