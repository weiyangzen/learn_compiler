# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_mocs.h

Source group: `group-001840-0e26f3e08653`
Grouped report: `Docs/researches/groups/group-001840-0e26f3e08653_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_mocs.h`
- Purpose: declares the MOCS init and dump entry points.
- Important symbols/configuration: `xe_mocs_init_early()`, `xe_mocs_init()`, `xe_mocs_dump()`.
- Dependencies/integration/risks: tiny surface, but these APIs are consumed early in GT bring-up before clients use cache indices such as `gt->mocs.uc_index`.
