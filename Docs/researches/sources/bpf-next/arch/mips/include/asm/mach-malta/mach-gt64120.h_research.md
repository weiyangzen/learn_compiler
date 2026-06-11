# Research: sources/bpf-next/arch/mips/include/asm/mach-malta/mach-gt64120.h

Source group: `group-000774-3d843a233b4d`
Grouped report: `Docs/researches/groups/group-000774-3d843a233b4d_research.md`

## `sources/bpf-next/arch/mips/include/asm/mach-malta/mach-gt64120.h`
Purpose: Malta GT64120 host bridge base declaration. It exports `_pcictrl_gt64120` and aliases `GT64120_BASE` to that runtime value, integrating the Malta board with GT64120-based PCI code. Risks/study: unlike Cobalt, the base is not a fixed constant.
