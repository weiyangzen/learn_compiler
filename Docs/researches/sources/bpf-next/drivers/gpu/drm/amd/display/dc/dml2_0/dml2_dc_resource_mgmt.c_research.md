# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.c

Source group: `group-001416-a8a659b5e3e5`
Grouped report: `Docs/researches/groups/group-001416-a8a659b5e3e5_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml2_dc_resource_mgmt.c`
- Purpose: bridge from DML-computed ODM/MPC requirements to concrete `dc_state.res_ctx.pipe_ctx` topology.
- Important symbols: plane/stream identity helpers (`get_plane_id`, `find_disp_cfg_idx_by_*`), pipe discovery/allocation helpers, ODM/MPC factor extraction (`get_target_*`, `get_source_*`), mapping engines (`map_pipes_for_stream`, `map_pipes_for_plane`, `map_dc_pipes_with_callbacks`, `dml2_map_dc_pipes`).
- Dependencies: DC core types/callbacks, internal wrapper context/types, and architecture-specific differences between DML2.0 legacy arrays and DML2.1 programming outputs.
- Integration role: final resource-management step that translates DML decisions into pipe trees, ODM chains, MPC blend trees, and per-pipe scaling/test-pattern setup.
- Risks: `validate_pipe_assignment` is effectively disabled, so many invariants rely on `ASSERT` only; `free_pipe` zeroes full `pipe_ctx`; mapping logic is full of topology assumptions around duplicated planes, phantom streams, and existing-state reuse.
- Study notes: there are two modes: callback-driven remap for flexible resource management, and a legacy direct pipe-tree builder. Architecture 2.1 reads ODM/DPP counts from generated programming instead of old `disp_cfg->hw` arrays.
