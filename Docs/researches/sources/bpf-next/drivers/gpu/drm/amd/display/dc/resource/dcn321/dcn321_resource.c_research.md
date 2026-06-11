# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c

Source group: `group-001444-c2c816c6fc65`
Grouped report: `Docs/researches/groups/group-001444-c2c816c6fc65_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn321/dcn321_resource.c`
- Purpose: full resource-pool constructor/destructor for the DCN3.2.1 ASIC family. It binds register lists to concrete block constructors, publishes resource callbacks, initializes `dc->caps`/`dc->debug`, and wires DML/DML2 integration.
- Important symbols/config: `res_cap_dcn321`, `plane_cap`, `debug_defaults_drv`, `config_defaults`, `dcn321_res_pool_funcs`, `dcn321_resource_construct`, and the many `*_create()` helpers for AUX/I2C/clock source/HUBBUB/HUBP/DPP/MPC/OPP/TG/link encoders/DWB/MMHUBBUB/DSC/HWSEQ. `read_pipe_fuses()` and the mutable globals `dcn3_21_ip`/`dcn3_21_soc` shape per-ASIC capability.
- Dependencies: pulls in a large cross-generation mix of constructors from DCN2.0/3.0/3.1/3.2 plus BIOS, IRQ, DMUB, link service, VM helper, and DML FPU code. Register initialization depends on the macro catalog from `dcn32_resource.h` and ASIC offset/mask headers.
- Integration role: this is the bridge from abstract `resource_pool` operations to actual DCN321 hardware blocks. It also exports higher-level policy by assigning function pointers like `validate_bandwidth = dcn32_validate_bandwidth`, `calculate_mall_ways_from_bytes = dcn32_calculate_mall_ways_from_bytes`, and populating `dc->dml2_options` with MALL/SubVP parameters.
- Risks: heavy hardcoding of caps and debug defaults means product policy is compiled into construction. `dcn3_21_ip.max_num_dpp/max_num_otg` are mutated globally based on pipe fuses, so cross-device reuse would need care. The destructor destroys `irqs` inside the per-pipe loop, which is unusual and assumes the destroy helper nulls safely. DML2 callback wiring uses `dcn30_can_support_mclk_switch_using_fw_based_vblank_stretch` rather than the visible DCN32 helper, which may be intentional reuse or a behavior mismatch to verify.
- Study notes: read this alongside `dcn32_resource.h` macros and `dcn32_resource_helpers.c`. The file is mostly plumbing, but the highest-signal areas are capability initialization, fuse handling, and `dc->dml2_options` population.
