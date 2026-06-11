# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_vm_madvise.c

Source group: `group-001845-2ee48e6680d9`
Grouped report: `Docs/researches/groups/group-001845-2ee48e6680d9_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_vm_madvise.c`
Purpose: implements VM madvise ioctl handling for per-range VMA memory attributes: preferred location, atomic policy, PAT index, and purgeable state. It also performs VMA splitting/collection and mapping invalidation when attributes change.

Important symbols/configuration: `xe_vm_madvise_ioctl()`, `get_vmas()`, `madvise_preferred_mem_loc()`, `madvise_atomic()`, `madvise_pat_index()`, `madvise_purgeable()`, `xe_bo_recompute_purgeable_state()`, `xe_vm_invalidate_madvise_range()`. The `madvise_funcs[]` dispatch table is the main type-to-handler mapping.

Dependencies: uses VM/VMA APIs from `xe_vm.*`, BO state from `xe_bo`, PAT rules from `xe_pat`, SVM/PT/TLB invalidation helpers, drm_exec for locking BOs, and the `drm_xe_madvise` UAPI.

Integration role: sits between userspace memory-advice policy and actual GPU mappings. It updates in-memory VMA/BO attributes, then zaps PTEs and flushes TLBs so later faults or accesses rebuild mappings with the new attributes.

Risks: attribute changes span both VMA-local and BO-global state, so correctness depends on holding `vm->lock` plus BO resv locks where required. Purgeable handling intentionally never “un-purges” a purged BO. PAT validation is security- and coherency-sensitive, especially around `XE_COH_NONE`, imported dma-bufs, and L2-flush-optimized devices. CPU-mirror/SVM ranges rely on notifier locking and range zapping rather than simple VMA invalidation.

Study notes: follow `xe_vm_madvise_ioctl()` top to bottom. The key branches are VMA collection/splitting, per-type validation, per-type mutation via `madvise_funcs[]`, then `xe_vm_invalidate_madvise_range()`. The purgeable-state aggregation logic is important because BO state depends on all VMAs, not just the current one.
