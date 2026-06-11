# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.c

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.c`
- Purpose: builds the DCE11.0 resource pool for Carrizo/Stoney-class display blocks, wiring register tables, object constructors, validation hooks, and teardown for timing generators, mem inputs, IPP/XFM/OPP, encoders, AUX/I2C, ABM/DMCU, clocks, IRQs, and optional underlay/FBC.
- Important symbols/config: `dce110_resource_construct()` is the top-level initializer; `dce110_res_pool_funcs` publishes the generation-specific callbacks; `carrizo_resource_cap`/`stoney_resource_cap`, `plane_cap`, `underlay_plane_cap`, `debug_defaults`, and `config_defaults` hardcode public capability and behavior defaults.
- Dependencies: relies heavily on shared DC core helpers such as `resource_construct`, `resource_map_pool_resources`, `resource_map_clock_resources`, `resource_build_info_frame`, `bw_calcs`, `bw_calcs_init`, and many DCE object constructors (`dce110_timing_generator_construct`, `dce_mem_input_construct`, `dce110_link_encoder_construct`, `dce110_aux_engine_construct`, etc.).
- Integration role: this file is the bridge from abstract `resource_pool`/`resource_funcs` to concrete DCE11 hardware instances; it also computes per-pipe PLL parameters in `dce110_resource_build_pipe_hw_param()`, enforces underlay-specific validation in `dce110_validate_surface_sets()`, and updates bandwidth data from PP clocks in `bw_calcs_data_update_from_pplib()`.
- Risks: many capabilities are literal constants rather than queried; link/AUX/HPD register selection uses transmitter/channel/hpd indexes that assume valid firmware topology; underlay setup performs direct power/timing programming in `dce110_acquire_underlay()` and has strict NV12-only placement rules; bandwidth logging compares against `dc->current_state` and assumes that state is initialized.
- Study notes: the file is a good reference for pre-DCN resource-pool architecture; compare `get_pixel_clock_parameters()` and `build_mapped_resource()` with later generations to see what logic stays shared versus what moves into newer pipe objects.
