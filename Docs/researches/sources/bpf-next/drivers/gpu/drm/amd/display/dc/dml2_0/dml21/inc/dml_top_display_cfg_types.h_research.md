# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_display_cfg_types.h

Source group: `group-001414-7e58d6950992`
Grouped report: `Docs/researches/groups/group-001414-7e58d6950992_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml_top_display_cfg_types.h`
- Purpose: defines the main display configuration input model for DML, including plane, stream, timing, scaling, tiling, writeback, cursor, TDLUT, VM, power-policy, and override knobs.
- Important symbols: capacity macros `DML2_MAX_PLANES`, `DML2_MAX_DCN_PIPES`, `DML2_MAX_MCACHES`, `DML2_MAX_WRITEBACK`; core enums such as `dml2_swizzle_mode`, `dml2_source_format_class`, `dml2_odm_mode`, `dml2_uclk_pstate_change_strategy`; top-level structs `dml2_plane_parameters`, `dml2_stream_parameters`, and `dml2_display_cfg`.
- Dependencies/integration: includes `dml2_external_lib_deps.h`; `dml2_display_cfg` is the primary input consumed by mode support and mode programming. `dml2_plane_mcache_configuration_descriptor` references `struct dml2_mcache_surface_allocation` by pointer, so it relies on a definition from another header.
- Risks: units vary heavily (`khz`, `mhz`, `uhz`, `ns`, pixels, lines), so call sites must normalize carefully; array sizing uses `DML2_MAX_PLANES` for both plane and stream descriptor storage; override blocks can silently bypass normal policy.
- Study notes: the comments in `dml2_plane_parameters` are important because `plane0`/`plane1` semantics change by pixel format; `stream_index` is the key join between plane and stream descriptors.
