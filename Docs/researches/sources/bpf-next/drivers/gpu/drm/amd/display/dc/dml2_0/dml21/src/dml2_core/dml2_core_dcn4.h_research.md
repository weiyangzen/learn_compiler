# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4.h

Source group: `group-001414-7e58d6950992`
Grouped report: `Docs/researches/groups/group-001414-7e58d6950992_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/src/dml2_core/dml2_core_dcn4.h`
- Purpose: declares the DCN4/DCN42 core entry points implemented in `dml2_core_dcn4.c`.
- Important symbols: prototypes for initialize, mode support, mode programming, informative population, and mcache allocation calculation.
- Dependencies/integration: uses incomplete struct types in pointer parameters, so callers only need matching declarations in scope; this header is the narrow interface for the DCN4-specific backend.
- Risks: no local includes or forward declarations beyond what the prototypes implicitly introduce, so include ordering matters if callers need the full struct definitions.
- Study notes: the split between `core_dcn4_initialize` and `core_dcn42_initialize` mirrors the two base IP capability tables in the `.c` file.
