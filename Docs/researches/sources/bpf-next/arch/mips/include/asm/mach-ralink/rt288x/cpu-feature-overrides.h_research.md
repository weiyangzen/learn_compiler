# Research: sources/bpf-next/arch/mips/include/asm/mach-ralink/rt288x/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ralink/rt288x/cpu-feature-overrides.h`
Purpose: RT288x CPU feature profile. It sets MIPS32r2-style embedded-core capabilities with 16-byte caches and no DSP/MT. Risks/study: the smaller cacheline size is the main divergence from later Ralink SoCs.
