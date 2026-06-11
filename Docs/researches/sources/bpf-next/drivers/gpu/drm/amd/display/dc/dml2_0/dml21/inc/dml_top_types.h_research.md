# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_types.h

Source group: `group-001414-7e58d6950992`
Grouped report: `Docs/researches/groups/group-001414-7e58d6950992_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_types.h`
- Purpose: umbrella API/types header tying together display config, SoC data, policy, register outputs, DMUB/FAMS2 payloads, mode-support results, and programming results.
- Important symbols: project/pstate/output enums, `dml2_options`, initialization/reset/check/build in-out structs, `dml2_mcache_surface_allocation`, `dml2_per_plane_programming`, `dml2_per_stream_programming`, `dml2_mode_support_info`, and `dml2_display_cfg_programming`.
- Dependencies/integration: includes the other DML top headers plus `dmub_cmd.h`; this is the public glue layer between DML calculation code and AMD display/DMUB consumers.
- Risks: many pointers in programming structs point back into arrays owned by the same aggregate output object, so shallow copies can invalidate relationships; `DML2_MAX_PLANES` is reused across several logically different arrays; `dmub_cmd` unions create an external ABI dependency for FAMS2 programming.
- Study notes: `dml2_mcache_surface_allocation` encodes slice boundaries, global cache IDs, and sharing rules in detail; `dml2_display_cfg_programming.informative` mixes debug/telemetry/legacy data with actionable outputs, so consumers need to distinguish required fields from diagnostics.
