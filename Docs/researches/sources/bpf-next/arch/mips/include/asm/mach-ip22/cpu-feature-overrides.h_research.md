# Research: sources/bpf-next/arch/mips/include/asm/mach-ip22/cpu-feature-overrides.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-ip22/cpu-feature-overrides.h`
Purpose: IP22 CPU feature baseline for a family with multiple processors. It sets only common-denominator properties and leaves some capabilities to other probe paths, integrating generic code with SGI Indy/Indigo2-class expectations. Risks/study: comments explicitly note some fields would need changing for other CPUs like R8000.
