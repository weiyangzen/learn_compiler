# Research: sources/bpf-next/arch/x86/kvm/mmu/mmutrace.h

Source group: `group-000937-9d56db7f5889`
Grouped report: `Docs/researches/groups/group-000937-9d56db7f5889_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/mmutrace.h`
- Purpose: tracepoint definitions for KVM MMU activity, covering page-table walks, SPTE changes, MMIO SPTE handling, page lifecycle, fast page faults, and hugepage splitting.
- Important symbols/configuration:
  - `TRACE_SYSTEM kvmmmu` namespaces all events under the MMU tracer.
  - `KVM_MMU_PAGE_FIELDS`, `KVM_MMU_PAGE_ASSIGN`, `KVM_MMU_PAGE_PRINTK()` provide reusable page-state formatting for lifecycle events.
  - `TRACE_DEFINE_ENUM(RET_PF_*)` exports page-fault result enums for user-visible trace decoding.
  - `kvm_mmu_trace_pferr_flags` maps x86 page-fault error bits into printable flags.
- Key events:
  - Walk/debug: `kvm_mmu_pagetable_walk`, `kvm_mmu_paging_element`, `kvm_mmu_walker_error`.
  - Page lifecycle: `kvm_mmu_get_page`, `kvm_mmu_sync_page`, `kvm_mmu_unsync_page`, `kvm_mmu_prepare_zap_page`.
  - MMIO/SPTE: `mark_mmio_spte`, `handle_mmio_page_fault`, `check_mmio_spte`, `kvm_mmu_set_spte`, `kvm_tdp_mmu_spte_changed`.
  - Fault/hot-path: `fast_page_fault`, `kvm_mmu_spte_requested`.
  - Global maintenance: `kvm_mmu_zap_all_fast`, `kvm_mmu_split_huge_page`.
- Dependencies:
  - Standard Linux tracing headers plus MMU/SPTE helpers referenced in print logic, e.g. `is_executable_pte()`, `shadow_present_mask`, `shadow_user_mask`, `get_mmio_spte_generation()`.
  - Includes `<trace/define_trace.h>` with `TRACE_INCLUDE_PATH mmu` and `TRACE_INCLUDE_FILE mmutrace`, so build integration depends on the file staying in that relative path.
- Integration role:
  - Acts as the observability layer for `mmu.c` and related TDP/shadow code; many code paths in `mmu.c` emit these events directly.
  - The event payloads mirror important internal concepts: `kvm_mmu_page` role/gfn/root state, fault error code, SPTE values before/after updates, and split/zap outcomes.
- Risks:
  - Trace print code dereferences live state like `*sptep`; if event sites ever violate expected locking/lifetime rules, tracing could become misleading.
  - Because enums and field meanings are consumed by tooling, semantic changes need coordination.
  - `KVM_MMU_PAGE_PRINTK()` decodes packed role bits directly; role layout changes must stay synchronized.
- Study notes:
  - Use this file as a map of what the MMU authors considered important to debug; it highlights the main state transitions in `mmu.c`.
  - `fast_page_fault` and `kvm_tdp_mmu_spte_changed` are especially useful anchors when correlating hot-path behavior with SPTE mutation logic.
