# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_userptr.h

Source group: `group-001844-5c33058954d8`
Grouped report: `Docs/researches/groups/group-001844-5c33058954d8_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_userptr.h`
- Purpose: public declarations and core data structures for userptr VM/VMA tracking, with feature-gated stub fallbacks when `CONFIG_DRM_GPUSVM` is disabled.
- Important symbols: `struct xe_userptr_vm` holds `repin_list`, `invalidated_lock`, and `invalidated`; `struct xe_userptr` holds list links, `drm_gpusvm_pages`, notifier state, deferred-finish/TLB-batch state, and `initial_bind`; API declarations cover setup/remove/destroy, pin/repin checks, and forced invalidation injection.
- Dependencies/integration: depends on DRM GPUSVM, notifier, scatterlist/spinlock/list primitives, and Xe TLB invalidation types. This header defines the locking contract in comments more than the `.c` file does.
- Risks/study notes: the comments are important because list mutations happen under different locks depending on direction; the stubbed non-GPUSVM path returns `-ENODEV` or no-ops, so callers must tolerate feature absence.
