# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.c

Source group: `group-001441-e2c6525b7ab9`
Grouped report: `Docs/researches/groups/group-001441-e2c6525b7ab9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.c`
- Purpose: DCN2.01 resource backend for the smaller “cyan_skillfish” class hardware, with a reduced display pipeline and no DSC/DWB support.
- Important symbols/config: local `dcn201_ip` and `dcn201_soc` hardcode the DML IP parameters and SOC clock states; `res_cap_dnc201` defines a 2 TG / 2 OPP / 4 plane / 2 PLL / 0 DSC / 0 DWB topology. `debug_defaults_drv` disables DMCU, WM-range programming, and enables tri-buffering.
- Core lifecycle: `dcn201_resource_construct()` sets caps, creates two clock sources plus DP DTO, DCCG, four HUBP/IPP/DPP pipes, two OPP/TG blocks, AUX/I2C, MPC, HUBBUB, DIO, then delegates audio/stream-encoder/HW-seq setup to generic `resource_construct()`. `dcn201_resource_destruct()` mirrors teardown.
- Reuse/integration: the backend deliberately reuses many DCN2 helpers: bandwidth validation (`dcn20_validate_bandwidth`), stream add/remove (`dcn20_add_stream_to_ctx`, `dcn20_remove_stream_from_ctx`), plane-state patching, MCIF params, and common DML pipe population. Only the generation-specific constructors and register tables are specialized.
- Dependencies: depends on DCN201-specific block constructors (`dcn201_*`) plus several DCN20/DCN10 shared components, DCE audio/clock/AUX/I2C, and DML FPU writeback helper `dcn201_populate_dml_writeback_from_context_fpu`.
- Risks/study notes: `dcn201_link_encoder_create()` indexes `link_enc_regs` by `enc_init_data->transmitter` directly, unlike DCN20/DCN21 which explicitly map transmitters; correctness depends on enum values lining up with the 2-entry array. As in other files, IRQ destruction is inside a per-pipe loop. The hardcoded DML tables are important because there is no SMU-driven bounding-box update path here.
