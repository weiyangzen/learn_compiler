# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c`
- Purpose: DCN 3.1.4 specialization layered on the DCN31 design. It keeps the same general architecture but swaps in DCN314 register lists, DCCG/HWSEQ/stream-encoder implementations, 4 DSCs, and custom bandwidth hooks.
- Important symbols/configuration: `res_cap_dcn314` largely mirrors DCN31 but raises `num_dsc` to 4; `debug_defaults_drv` adds aggressive clock/power defaults and seamless ODM support; `dcn314_res_pool_funcs` installs `dcn314_validate_bandwidth()`, `dcn314_populate_dml_pipes_from_context()`, `dcn314_update_bw_bounding_box()`, and `get_preferred_eng_id_dpia()`. `dpia_to_preferred_enc_id_table` encodes a preferred DIGC/DIGD mapping for four DPIAs.
- Dependencies: inherits much of DCN31’s constructor stack, but uses `dcn314_*` blocks for init, DCCG, stream encoder, timing generator, HWSEQ, and FPU bandwidth helpers. It also defines its own base-address macros and scratch-register offsets for this ASIC.
- Integration role: `dcn314_resource_construct()` creates the same major objects as DCN31, hard-sets `usb4_dpia_count = 4`, disables some power optimizations at runtime (`disable_dpp_power_gate`, `disable_hubp_power_gate`, `root_clock_optimization = 0`), then exposes DCN314-specific bandwidth and DPIA encoder preferences to the DC core.
- Risks: visible duplication from DCN31 increases divergence risk; teardown retains the IRQ-destroy-in-loop pattern; HPO VPG mapping comments and code are inconsistent (`vpg_inst = hpo_dp_inst + 5` while the comment says it maps to `6-9`), so that mapping merits validation; this snippet uses `dcn3_14_ip` in hubbub/bandwidth paths but does not show local bounding-box initialization.
- Study notes: this file is best read as a delta against `dcn31_resource.c`: focus on the altered register tables, `dcn314_dio_stream_encoder_construct()`, `dcn314_validate_bandwidth()`, and the DPIA preference policy.
