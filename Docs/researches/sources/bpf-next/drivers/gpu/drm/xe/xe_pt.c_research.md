# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_pt.c

Source group: `group-001841-cce9faf8664b`
Grouped report: `Docs/researches/groups/group-001841-cce9faf8664b_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_pt.c`
- Purpose: the core Xe GPU page-table builder/updater. It allocates PT objects, stages bind/unbind operations, manages shared-vs-private PT updates, zaps mappings, and submits PT updates plus TLB invalidation/page-reclaim jobs.
- Important symbols: `struct xe_pt_dir`, `xe_pt_create/populate_empty/destroy/clear`, `xe_pt_stage_bind()` and walk callbacks, `xe_pt_stage_unbind()`, `xe_pt_update_ops_prepare/run/fini/abort()`, `xe_pt_zap_ptes*()`, PRL generation helpers, commit/abort helpers for staged PT state.
- Dependencies/integration: sits between VM/VMA/SVM abstractions and lower migrate/TLB invalidation/job infrastructure; uses PAT indices, BO placement, userptr/SVM notifier locking, exec queues, DMA-resv fencing, page reclaim assist, and per-tile PT roots.
- Risks/study notes: this is the highest-risk file in the set. Key complexities are shared PT staging, rebind vs bind semantics, scratch/null/purged BO handling, compact 64K L0 tables, atomic-access bits, and dependency ordering against VM/range fences. Locking contracts are explicit and differ for normal VMA, userptr, and SVM range paths.
