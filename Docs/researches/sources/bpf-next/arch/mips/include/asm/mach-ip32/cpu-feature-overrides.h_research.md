# Research: sources/bpf-next/arch/mips/include/asm/mach-ip32/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip32/cpu-feature-overrides.h`
Purpose: IP32 CPU feature profile with a notable LL/SC exception for 64-bit R5000/Nevada. It fixes common capabilities and leaves many CPU-family specifics to generic code, integrating O2-class hardware with core MIPS logic. Risks/study: the LL/SC disable is explicitly a correctness workaround for XKPHYS uncached behavior.
