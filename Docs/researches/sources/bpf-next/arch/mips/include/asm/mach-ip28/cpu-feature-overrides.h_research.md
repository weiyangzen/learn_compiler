# Research: sources/bpf-next/arch/mips/include/asm/mach-ip28/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip28/cpu-feature-overrides.h`
Purpose: IP28 CPU feature profile for R10000-family systems. It sets conservative capability macros, 64-bit/cache behavior, and disables LL/SC, integrating generic code with SGI IP28 CPU assumptions. Risks/study: comments note `cpu_has_dc_aliases` deserves probe-time handling.
