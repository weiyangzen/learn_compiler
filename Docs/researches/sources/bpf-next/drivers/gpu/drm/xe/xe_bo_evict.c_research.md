# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_bo_evict.c

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_evict.c`
- Purpose: orchestrates bulk BO eviction/restore for suspend, resume, notifier preparation, and device removal.
- Important symbols/configuration: `xe_bo_apply_to_pinned()`, `xe_bo_evict_all_user()`, `xe_bo_evict_all()`, `xe_bo_restore_early()`, `xe_bo_restore_late()`, `xe_bo_pci_dev_remove_all()`, `xe_bo_pinned_init()`.
- Dependencies: pinned-list state in `xe_device`, per-BO helpers from `xe_bo.c`, tile migration wait (`xe_tile_migrate_wait()`), TTM manager-wide eviction APIs, GGTT remap on restore.
- Integration role: this is the policy layer above per-BO migration. It decides ordering: user BOs first, then late external/kernel pinned BOs, then early kernel BOs; restore mirrors that ordering.
- Risks: list movement is lock-sensitive and interacts with PM notifier races; comments note objects may become unpinned while iterating. Device-removal behavior intentionally purges most memory and only preserves/moves specific exported/SVM-style objects.
- Study notes: early vs late pinned lists matter. “Early” kernel BOs must be restorable before GT init; “late” objects may use blitter-assisted restore after GT comes back.
