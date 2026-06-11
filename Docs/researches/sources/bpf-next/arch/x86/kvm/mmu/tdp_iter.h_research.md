# Research: sources/bpf-next/arch/x86/kvm/mmu/tdp_iter.h

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_iter.h`
- Purpose: defines the TDP iterator state plus low-level SPTE read/write helpers for RCU-protected TDP page tables.
- Important symbols: `kvm_tdp_mmu_read_spte()`, atomic and non-atomic write helpers, `kvm_tdp_mmu_spte_need_atomic_update()`, `tdp_mmu_clear_spte_bits()`, `struct tdp_iter`, and iteration macros like `for_each_tdp_pte_min_level()`.
- Dependencies/integration: builds directly on SPTE semantics from `spte.h`; all TDP walkers/updaters use these helpers to decide when atomic mutation is required.
- Risks: atomic-vs-non-atomic selection is central to avoiding lost dirty/accessed/writeable state under lockless readers and fast page faults. Misusing the iteration macros can silently traverse broader ranges or wrong minimum levels.
- Study notes: this header is effectively the concurrency contract for TDP SPTE mutation.
