# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.c

Source group: `group-001413-904ddf8050a6`
Grouped report: `Docs/researches/groups/group-001413-904ddf8050a6_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/dml21_translation_helper.c`
- Translation layer between DC driver state (`dc`, `dc_state`, `dc_stream_state`, `dc_plane_state`, `pipe_ctx`) and DML2.1 input/output structures.
- Main responsibilities:
  - Initialize DML2.1 options and SOC/IP selection: `dml21_populate_dml_init_params`, `dml21_populate_pmo_options`, `dml21_dcn_revision_to_dml2_project_id`.
  - Convert DC stream/plane/timing/output/scaler state into `dml2_display_cfg`: `dml21_map_dc_state_into_dml_display_cfg` plus helper populators.
  - Copy DML results back into DC clock/watermark state: `dml21_copy_clocks_to_dc_state`, `dml21_extract_watermark_sets`, `dml21_set_dc_p_state_type`.
- Dependencies are extensive and driver-facing: DML2 core headers, DC internal types, SOC/IP translator callbacks, scaler-building callbacks, and stream/plane debug flags.
- Integration role: this is the semantic bridge that lets DML2.1 operate as a backend optimizer while DC remains the owner of display topology and resource objects.
- Risks:
  - Several “dummy plane”/“dummy surface” paths synthesize a plane for blanked streams; those defaults cap viewport to 4K and hardcode format/tiling, so they are correctness-sensitive.
  - `map_stream_to_dml21_display_cfg`/`map_plane_to_dml21_display_cfg` use a `-1` sentinel path but return unsigned values; callers store into signed ints, which works by convention but is type-fragile.
  - `populate_dml21_output_config_from_stream_state` leaves `output_dp_link_rate` at `na` and `output_disabled = true` for all cases visible here, with a TODO for validation output. That suggests some fields are intentionally incomplete or populated later.
  - Swizzle conversion deliberately falls back for unsupported modes, especially on N-1 paths; that is practical but can hide capability mismatches.
- Study note: read this file alongside DML2 display config types; most policy/debug knobs entering DML2.1 are injected here rather than in the wrapper itself.
