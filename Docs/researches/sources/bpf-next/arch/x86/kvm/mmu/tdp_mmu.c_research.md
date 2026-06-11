# Research: sources/bpf-next/arch/x86/kvm/mmu/tdp_mmu.c

Source group: `group-000938-d17f19cfe87c`
Grouped report: `Docs/researches/groups/group-000938-d17f19cfe87c_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/tdp_mmu.c`
- Purpose: main implementation of the TDP MMU: root lifecycle, page-table allocation/free, SPTE mutation bookkeeping, mapping faults, zapping, aging, write-protection, dirty clearing, splitting/collapsing huge pages, and lockless walk support.
- Important symbols: root management (`kvm_mmu_init_tdp_mmu()`, `kvm_tdp_mmu_alloc_root()`, `kvm_tdp_mmu_put_root()`, invalidation/zap helpers), mutation core (`handle_changed_spte()`, `tdp_mmu_set_spte_atomic()`, `tdp_mmu_set_spte()`), fault path (`kvm_tdp_mmu_map()`), range operations (`kvm_tdp_mmu_unmap_gfn_range()`, `kvm_tdp_mmu_age_gfn_range()`, `kvm_tdp_mmu_wrprot_slot()`, `kvm_tdp_mmu_clear_dirty_slot()`), and huge-page maintenance (`kvm_tdp_mmu_try_split_huge_pages()`, `kvm_tdp_mmu_recover_huge_pages()`).
- Dependencies/integration: depends on RCU, MMU lock read/write yielding, iterator APIs, SPTE helpers, memslot filters, vendor external-SPTE hooks for mirrored roots, page accounting/statistics, and remote TLB flush policy.
- Risks: this file is concurrency-dense. Key hazards are frozen SPTE handling, shared vs exclusive `mmu_lock` paths, root refcount/lifetime rules, recursive page-table removal, mirrored-root external page-table synchronization, and assumptions that PFN replacement never happens without prior zap.
- Study notes: follow three threads separately: root lifecycle, SPTE state transitions, and long-running range walkers that can yield. `handle_changed_spte()` is the bookkeeping choke point.
