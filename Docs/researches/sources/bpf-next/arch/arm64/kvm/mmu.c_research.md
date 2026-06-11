# Research: sources/bpf-next/arch/arm64/kvm/mmu.c

Source group: `group-000738-71a774e448f6`
Grouped report: `Docs/researches/groups/group-000738-71a774e448f6_research.md`

## `sources/bpf-next/arch/arm64/kvm/mmu.c`
- Purpose: top-level arm64 KVM MMU management: hyp mappings, stage-2 MMU lifecycle, guest abort resolution, memslot/map/unmap/flush/write-protect flows, and host/pKVM sharing utilities.
- Important symbols: `kvm_init_stage2_mmu()` / `kvm_free_stage2_pgd()` / `kvm_uninit_stage2_mmu()` manage stage-2 lifetime; `kvm_handle_guest_abort()` is the main stage-2 fault handler; `user_mem_abort()`, `gmem_abort()`, `pkvm_mem_abort()` resolve different backing types; `create_hyp_mappings()`, `create_hyp_io_mappings()`, `create_hyp_exec_mappings()`, `create_hyp_stack()` manage EL2 mappings.
- Page-table plumbing: `kvm_s2_mm_ops` and `kvm_hyp_mm_ops` bind the generic pgtable engine to host memory alloc/free/cache/TLB routines; `KVM_PGT_FN()` selects normal vs protected implementations.
- Fault flow: `kvm_handle_guest_abort()` validates ESR/FSC, resolves nested shadow stage-2 translations, distinguishes MMIO vs memory, handles access-flag faults, then dispatches to GMem/user/pKVM mapping paths. `kvm_s2_fault_*` helpers encapsulate VMA lookup, PFN pinning, permission derivation, THP/block sizing, and final map/relax operation.
- Memslot/dirty logging: `kvm_mmu_wp_memory_region()`, `kvm_mmu_split_memory_region()`, `kvm_arch_mmu_enable_log_dirty_pt_masked()`, and `kvm_arch_commit_memory_region()` coordinate write-protecting and splitting stage-2 mappings for dirty logging.
- TLB/cache maintenance: uses stage-2 unmap/flush/write-protect helpers, remote TLB flush calls, and cache flushing for non-FWB systems. `kvm_set_way_flush()` / `kvm_toggle_cache()` handle guest set/way cache maintenance policy.
- Hyp-sharing/private VA: tracks shared PFNs with an rbtree for pKVM host<->hyp sharing, and maintains a downward-growing private EL2 VA allocator under `io_map_base`.
- Dependencies: very broad: MMU, page pinning, hugetlb/THP, MTE, pKVM, nested S2, tracepoints, hyp calls, and the generic pgtable API from `pgtable.c`.
- Integration role: this is the orchestrator tying the generic page-table library to the rest of arm64 KVM runtime and host memory management.
- Risks: it mixes concurrency (`mmu_lock`, SRCU, mmap lock, invalidate sequence), host/user memory pinning, nested translation, protected VM policy, and huge-page/block mapping decisions. Subtle races around `mmu_invalidate_seq`, incorrect cacheability decisions, or wrong mapping-size upgrades would be hard to diagnose.
- Study notes: split study into four themes: hyp mapping setup, stage-2 MMU lifecycle, guest-abort resolution, and dirty-logging/memslot maintenance. The `struct kvm_s2_fault_desc` plus `struct kvm_s2_fault_vma_info` helpers are the cleanest entry point into the fault path.
