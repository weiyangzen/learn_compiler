# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_userptr.c

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_userptr.c`
- Purpose: manages userptr VMA page pinning, MMU interval notifier invalidation, deferred TLB invalidation completion, and repin/rebind bookkeeping.
- Important symbols: advisory checks (`xe_vma_userptr_check_repin`, `__xe_vm_userptr_needs_repin`, `xe_vm_userptr_check_repin`), pin path (`xe_vma_userptr_pin_pages`, `xe_vm_userptr_pin`), two-pass invalidation machinery (`xe_vma_userptr_invalidate_pass1`, `xe_vma_userptr_do_inval`, `xe_vma_userptr_complete_tlb_inval`, notifier start/finish callbacks), lifecycle setup/removal (`xe_userptr_setup`, `xe_userptr_remove`, `xe_userptr_destroy`), and optional test hook `xe_vma_userptr_force_invalidate`.
- Dependencies/integration: tightly integrated with `drm_gpusvm`, `mmu_interval_notifier`, VM reservation fences, Xe TLB invalidation batching, and BO/VMA rebind workflows. Tracepoints from `xe_trace_bo.h` mark invalidate start/complete.
- Risks/study notes: locking is intricate: `vm->lock`, `svm.gpusvm.notifier_lock`, VM reservation, and `invalidated_lock` each protect different phases. The two-pass notifier path exists to pipeline TLB invalidations before waiting, which improves overlap but creates stateful `finish_inuse`/`tlb_inval_submitted` invariants. Error recovery in `xe_vm_userptr_pin()` explicitly handles `-EFAULT` by invalidating the VMA after waiting for pending binds.
