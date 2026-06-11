# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c

Source group: `group-001444-c2c816c6fc65`
Grouped report: `Docs/researches/groups/group-001444-c2c816c6fc65_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn35/dcn35_resource.c`
- Purpose: DCN3.5 resource-pool implementation. It mirrors the DCN321 constructor pattern but updates block constructors, power-gating/FGCG control, Replay support, DML2-driven validation, and newer capability defaults.
- Important symbols/config: `res_cap_dcn35`, `plane_cap`, `debug_defaults_drv`, `panel_config_defaults`, `dcn35_validate_bandwidth`, `dcn35_patch_unknown_plane_state`, `dcn35_res_pool_funcs`, `dcn35_resource_construct`, `dcn35_get_preferred_eng_id_dpia`, and the creation/destruction helpers for all HW blocks. `dc->dml2_options` is tuned here for ODM minimization, windowed MPO ODM, DET segment sizing, and request limits.
- Dependencies: combines DCN3.5 block constructors with older shared code from DCN2.x/3.x, `dml2_wrapper`, DMUB PSR/Replay, link encoder assignment helpers, pg control, and DML FPU routines. It still initializes legacy `dc->dml` as a temporary compatibility path.
- Integration role: primary per-ASIC bring-up path for DCN3.5. It exposes a different validation model than DCN321: `validate_bandwidth` goes through `dml2_validate()` and optionally `dcn35_decide_zstate_support()`, while construction adds replay, pg control, more clock-gating knobs, and DPIA routing policy.
- Risks: several comments and values deserve scrutiny: a comment says “DCN3.5 has 6 DPIA” while `usb4_dpia_count` is set to `4`; hubbub construct arguments are hardcoded (`384/8/1792`) instead of sourced from DML IP; production debug defaults disable many power gates; destructor again destroys IRQ service inside a pipe loop. There is also transitional complexity from maintaining both DML1 initialization and DML2 validation.
- Study notes: compare against `dcn321_resource.c` to see architectural evolution. The major deltas are DML2-first validation, Replay/PG control objects, FGCG hooks after block construction, DPIA/link-encoder routing, and broader power-management capability flags.
