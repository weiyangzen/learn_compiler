# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_bo_evict.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_bo_evict.h`
- Purpose: exports BO bulk-eviction/restore lifecycle APIs.
- Important symbols/configuration: declarations for all-user eviction, full eviction, prepare/unprepare, early/late restore, PCI removal, and pinned tracking init.
- Dependencies: depends only on `struct xe_device` forward declaration.
- Integration role: consumed by device suspend/remove/probe code to hook BO preservation into the larger device lifecycle.
- Risks: none in this header itself; behavior is entirely defined by the `.c` implementation.
- Study notes: the API shape reveals the lifecycle checkpoints Xe cares about: notifier prepare, suspend eviction, early resume, late resume, and hot-remove cleanup.
