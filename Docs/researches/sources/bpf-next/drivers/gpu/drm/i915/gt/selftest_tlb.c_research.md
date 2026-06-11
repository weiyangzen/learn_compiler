# Research: sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_tlb.c

Source group: `group-001681-3cbfbf10d7e7`
Grouped report: `Docs/researches/groups/group-001681-3cbfbf10d7e7_research.md`

## `sources/bpf-next/drivers/gpu/drm/i915/gt/selftest_tlb.c`
- Purpose: validates that TLB invalidation revokes stale PTE translations for active GPU requests.
- Important symbols/configuration: `pte_tlbinv()` is the core harness: it pins a batch and one or two VMAs (`va`, `vb`), runs a spinning `MI_CONDITIONAL_BATCH_BUFFER_END` loop against one mapping, rewrites the PTE to another backing store, then calls a supplied invalidate function and expects the loop to terminate. `mem_tlbinv()` iterates engines, VM page sizes, and invalidate lengths. `tlbinv_full()` wires the test to `intel_gt_invalidate_tlb_full()`.
- Dependencies: PPGTT creation, VMA pin/unbind, direct page-table insertion via `vm->insert_entries()`, request emission, LMEM vs SMEM object creation, random offset selection, and page-size/runtime-info helpers.
- Integration role: provides a live proof that the GT-wide TLB invalidation path actually makes in-flight GPU memory references observe new mappings.
- Risks: the test directly overwrites VMA node state (`vb->node = va->node`) to force same-PTE replacement, which is intentionally invasive. It also depends on engine/class-specific behavior of `MI_CONDITIONAL_BATCH_BUFFER_END`, especially the Gen8 VCS note about double-DWORD comparison.
- Study notes: the central idea is “spin on old translation, rewrite PTE, invalidate, ensure completion”; that makes this file a strong reference for how i915 tests mapping coherency rather than mere CPU page-table updates.
