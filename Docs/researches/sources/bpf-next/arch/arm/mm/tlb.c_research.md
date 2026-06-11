# Research: sources/bpf-next/arch/arm/mm/tlb.c

Source group: `group-000716-20c478bf1d28`
Grouped report: `Docs/researches/groups/group-000716-20c478bf1d28_research.md`

## `sources/bpf-next/arch/arm/mm/tlb.c`
Purpose: C registry wiring assembly TLB flush routines into `struct cpu_tlb_fns` instances per architecture family. Important symbols: `v4_tlb_fns`, `v4wb_tlb_fns`, `v4wbi_tlb_fns`, `v6wbi_tlb_fns`, `v7wbi_tlb_fns`, `fa_tlb_fns`; v7 selects SMP vs UP `tlb_flags` and embeds an `.alt.smp.init` patch record for `CONFIG_SMP_ON_UP`. Dependencies/integration: consumed by proc-info structures in assembly files; includes `asm/tlbflush.h` for flag constants and struct layout. Risks/study notes: `static_assert` on `offsetof(..., tlb_flags)` shows the runtime patch record is layout-sensitive.
