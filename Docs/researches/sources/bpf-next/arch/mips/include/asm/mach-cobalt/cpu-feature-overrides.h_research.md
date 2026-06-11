# Research: sources/bpf-next/arch/mips/include/asm/mach-cobalt/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-cobalt/cpu-feature-overrides.h`
Purpose: Cobalt CPU capability profile. It sets classic 32-bit MIPS feature flags, toggles `cpu_has_llsc` off for 64-bit builds, and fixes line sizes/inclusive-cache behavior, integrating generic kernel code with this older platform’s CPU assumptions. Risks/study: this header is intentionally conservative: no prefetch, no EJTAG, no DSP, no MIPS32/64 ISA generations.
