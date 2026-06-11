# Research: sources/bpf-next/arch/loongarch/kernel/rethook.c

Source group: `group-000749-475a2bdcca95`
Grouped report: `Docs/researches/groups/group-000749-475a2bdcca95_research.md`

## `sources/bpf-next/arch/loongarch/kernel/rethook.c`
Purpose: LoongArch arch glue for generic return hooks. Important symbols are `arch_rethook_trampoline_callback` and `arch_rethook_prepare`; preparation stores the original RA from `regs->regs[1]` and rewrites it to `arch_rethook_trampoline`. Dependencies are generic `rethook` core and pt_regs RA convention. Integration role: enables return-address interception for rethook consumers such as tracing/probing. Study note: `mcount` flag is accepted but unused in this arch implementation.
