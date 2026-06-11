# Research: sources/bpf-next/arch/x86/kvm/mmu/mmu.c

Source group: `group-000937-9d56db7f5889`
Grouped report: `Docs/researches/groups/group-000937-9d56db7f5889_research.md`

## `sources/bpf-next/arch/x86/kvm/mmu/mmu.c`
- Purpose: core x86 KVM MMU implementation for both legacy shadow paging and TDP/NPT/EPT-style direct translation. It owns SPTE lifecycle, guest fault handling, root allocation/reuse, reverse mappings, hugepage policy, MMIO SPTEs, unsync shadow-page tracking, and VM/vCPU MMU init/teardown.
- Important global/config state:
  - `tdp_enabled`, `tdp_mmu_enabled`, `tdp_mmu_allowed`, `tdp_root_level`, `max_tdp_level`, `max_huge_page_level`.
  - NX hugepage mitigation knobs: `nx_huge_pages`, `nx_huge_pages_recovery_ratio`, `nx_huge_pages_recovery_period_ms`, `nx_hugepage_mitigation_hard_disabled`.
  - `force_flush_and_sync_on_reuse` controls extra flush/sync when reusing cached roots.
  - Behavior is heavily split by `CONFIG_X86_64`, `CONFIG_PREEMPT_RT`, `CONFIG_HYPERV`, `CONFIG_KVM_GUEST_MEMFD`, `CONFIG_KVM_GENERIC_MEMORY_ATTRIBUTES`.
- Key data structures and symbols:
  - `struct pte_list_desc`: compact custom list node for rmaps and parent-SPTE lists; optimized for small fanout.
  - `struct kvm_shadow_walk_iterator`, `struct rmap_iterator`, `struct slot_rmap_walk_iterator`: internal walkers for shadow trees and rmaps.
  - SPTE primitives: `mmu_spte_set()`, `mmu_spte_update()`, `mmu_spte_clear_track_bits()`, `mmu_spte_get_lockless()`.
  - Rmap machinery: `pte_list_add/remove`, `rmap_add/remove`, `rmap_write_protect`, `kvm_zap_all_rmap_sptes`, `__walk_slot_rmaps`.
  - Shadow-page lifecycle: `kvm_mmu_find_shadow_page`, `kvm_mmu_alloc_shadow_page`, `kvm_mmu_prepare_zap_page`, `kvm_mmu_commit_zap_page`, `kvm_mmu_zap_oldest_mmu_pages`.
  - Fault path: `fast_page_fault()`, `direct_page_fault()`, `kvm_tdp_mmu_page_fault()`, `kvm_mmu_faultin_pfn()`, `kvm_mmu_page_fault()`.
- Dependencies visible here:
  - Internal MMU headers: `mmu.h`, `mmu_internal.h`, `tdp_mmu.h`, `spte.h`, `kvm_emulate.h`, `page_track.h`.
  - Architecture hooks and vendor paths through `kvm_x86_ops`, `kvm_x86_call(...)`, TDP helpers, and three `paging_tmpl.h` instantiations (`PTTYPE_EPT`, `64`, `32`).
  - Linux MM, locking, cache, RCU/SRCU, kthread/vhost-task, tracepoints, page-table helpers, and VMX/SVM-related constants.
- Integration role:
  - Bridges guest-visible paging modes to KVM’s internal `struct kvm_mmu` contexts (`root_mmu`, `guest_mmu`, `nested_mmu`).
  - Coordinates with memslots, dirty logging, page tracking, async page faults, guest_memfd/private memory, and remote TLB invalidation.
  - Exposes exported entry points used by the rest of x86 KVM: init/reset/load/unload, invalidate/zap helpers, pre-faulting, guest-mode root management, and hugepage recovery.
- Concurrency/memory-ordering themes:
  - Locking is split between `mmu_lock` read/write modes, per-rmap lock bits, `slots_lock`, `srcu`, RCU, IRQ disabling for lockless walks, and special TDP page locks.
  - There are many explicit barriers (`smp_mb`, `smp_store_release`, `try_cmpxchg_acquire`, etc.) to make lockless SPTE reads, unsync tracking, and notifier interactions safe.
  - Shadow and TDP MMUs diverge in locking: shadow usually mutates under write lock, TDP often under read lock plus atomic/SPTE-specific rules.
- Main risks:
  - Extremely stateful code with many mode combinations: direct vs shadow, nested vs non-nested, 32/PAE/64-bit guest paging, private/shared memory, dirty logging, NX hugepage mitigation.
  - Correctness depends on subtle ordering around SPTE updates, lockless walks, mmu notifier invalidation, and root obsolescence detection.
  - Rmap integrity and unsync shadow-page state are fragile; misordered updates can create stale mappings or missed flushes.
  - Hugepage split/recovery logic interacts with dirty logging and NX mitigation; wrong accounting could cause churn or incorrect permissions.
- Study notes:
  - Read this file by subsystem, not top-to-bottom: SPTE ops -> rmaps -> shadow-page lifecycle -> fault flow -> root management -> MMU mode init -> hugepage/NX recovery.
  - Follow `struct kvm_page_fault` from `kvm_mmu_do_page_fault()` into `direct_page_fault()` / `kvm_tdp_mmu_page_fault()` to understand the hot path.
  - The `paging_tmpl.h` inclusions are essential: much of guest-walk/sync behavior is generated there, not handwritten in this file.
  - `kvm_calc_cpu_role()`, `kvm_init_*_mmu()`, and reserved-bit reset helpers define how guest control registers become cached MMU behavior.
