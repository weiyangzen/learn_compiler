# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_dep_scheduler.h

Source group: `group-001832-e868ca13ed30`
Grouped report: `Docs/researches/groups/group-001832-e868ca13ed30_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_dep_scheduler.h`
- Purpose: public API for creating/finalizing/accessing the generic dependency scheduler.
- Important symbols/configuration: `xe_dep_scheduler_create()`, `xe_dep_scheduler_fini()`, `xe_dep_scheduler_entity()`.
- Dependencies: forward declarations for scheduler entity, workqueue, device.
- Integration role: lets other Xe subsystems queue custom dependency jobs without depending on the private scheduler struct layout.
- Risks: none in the header itself.
- Study notes: the exposed entity accessor strongly implies callers submit jobs through standard DRM scheduler entity mechanisms.
