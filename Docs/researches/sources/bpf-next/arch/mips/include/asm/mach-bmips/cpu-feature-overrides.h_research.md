# Research: sources/bpf-next/arch/mips/include/asm/mach-bmips/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-bmips/cpu-feature-overrides.h`
Purpose: minimal CPU feature overrides shared by BMIPS processors. It only asserts invariant properties like `cpu_has_vtag_icache = 0`, remote-store icache snooping, and MIPS32R1 ISA compatibility; integration role is narrowing generic probe behavior for BMIPS families. Risks/study: intentionally sparse, so platform-specific headers must override anything non-invariant.
