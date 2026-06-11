# Research: sources/bpf-next/arch/x86/hyperv/mmu.c

Source group: `group-000912-1dca7037444f`
Grouped report: `Docs/researches/groups/group-000912-1dca7037444f_research.md`

## `sources/bpf-next/arch/x86/hyperv/mmu.c`
- Purpose: Hyper-V paravirtual remote TLB flush implementation.
- Important symbols/config: `fill_gva_list()`, `hyperv_flush_tlb_multi()`, `hyperv_flush_tlb_others_ex()`, `HV_TLB_FLUSH_UNIT`, and `hyperv_setup_mmu_ops()`.
- Dependencies/integration: hooks `pv_ops.mmu.flush_tlb_multi`, uses Hyper-V flush hypercalls, per-CPU input buffers, VP-number mapping, and x86 lazy-TLB state.
- Risks/study notes: chooses between basic and “_EX” hypercalls based on whether all target VPs fit in a 64-bit mask. When freed page tables are not involved, lazy CPUs may be skipped. Large ranges degrade to address-space flush hypercalls.
