# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn303/dcn303_resource.c`
- Purpose: DCN 3.0.3/Beige Goby resource-pool implementation, essentially a reduced 2-pipe variant of the DCN302 design.
- Important symbols/configuration: `res_cap_dcn303` trims the model to 2 TG/OPP/DPP/audio/stream encoders, 1 MPC 3D LUT, 2 DSCs; `debug_defaults_drv.pipe_split_policy = MPC_SPLIT_AVOID`; `dc->config.dc_mode_clk_limit_support = true`; panel defaults again enable PSR.
- Dependencies: same DCN30/DCN20 object constructors, `dmub_psr_create()`, `link_service` OEM DDC support, DML/FPU update hook `dcn303_fpu_update_bw_bounding_box()`, and `dal_irq_service_dcn303_create()`.
- Integration role: `dcn303_resource_construct()` creates a minimal DCN3 pipeline, builds DML state from `dcn3_03_soc`/`dcn3_03_ip`, then hands off generic resource creation to `resource_construct()`.
- Risks: teardown repeats the same IRQ-destroy-in-loop pattern; `init_soc_bounding_box()` logs `"/n"` instead of `"\n"`; the visible `link_regs()` omits the `DPCS_DCN2_REG_LIST(id)` that DCN302 includes while `le_shift/le_mask` still carry DPCS fields, so the register-table shape deserves scrutiny.
- Study notes: this file is useful for identifying which parts of the larger DCN302 flow are truly mandatory versus just scaled by pipe count.
