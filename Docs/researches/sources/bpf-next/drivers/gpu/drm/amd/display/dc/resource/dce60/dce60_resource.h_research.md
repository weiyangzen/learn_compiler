# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.h

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.h`
- Purpose: declares constructors for the DCE6 family variants covered by the implementation file.
- Important symbols/config: exports `dce60_create_resource_pool()`, `dce61_create_resource_pool()`, and `dce64_create_resource_pool()`.
- Dependencies: only `core_types.h` plus forward declarations.
- Integration role: gives the ASIC-selection layer a single header for all DCE6.x entry points.
- Risks: the variant split is purely by constructor name; the type system does not distinguish the resulting pool capabilities.
- Study notes: the three exported constructors match the three large near-duplicate setup paths in the `.c`, which is useful when tracing ASIC family dispatch.
