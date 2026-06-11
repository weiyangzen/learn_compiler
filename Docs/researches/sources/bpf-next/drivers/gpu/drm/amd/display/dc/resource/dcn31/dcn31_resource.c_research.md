# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c

Source group: `group-001442-72e8ab1903c1`
Grouped report: `Docs/researches/groups/group-001442-72e8ab1903c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn31/dcn31_resource.c`
- Purpose: DCN 3.1 resource-pool implementation for Yellow Carp-era APUs. This is the first file here that adds HPO DP encoders, APG blocks, Replay, richer bandwidth policy, and encoder-switch support.
- Important symbols/configuration: `res_cap_dcn31` adds `num_dig_link_enc`, HPO DP stream/link encoder counts, 5 PLLs, and Replay/PSR-capable plumbing; `debug_defaults_drv` enables pstate/zstate-related behavior and low-power knobs; `panel_config_defaults` adds ILR optimization; `dcn31_res_pool_funcs` overrides bandwidth validation, DML pipe population, writeback, MCIF arbitration, encoder assignment, encoder switching, and DET-buffer reporting.
- Dependencies: many DCN31-specific blocks (`hubbub31_construct`, `hubp31_construct`, `dcn31_*_construct`, HPO DP encoders), DCN30/DCN20 common logic, DMUB PSR/Replay, link-encoder assignment helpers, and FPU-driven DML/bandwidth helpers.
- Integration role: `dcn31_resource_construct()` configures clocks, DCCG, IRQs, hubbub, DIO, per-pipe blocks, PSR, Replay, ABM, MPC/DSC, AUX/I2C, USB4 DPIA count, then calls generic `resource_construct()`. `dcn31_validate_bandwidth()` and `dcn31_populate_dml_pipes_from_context()` inject DCN31-specific DML policy such as hostvm/gpuvm flags, immediate-flip assumptions, DSC input BPC, and adaptive DET sizing.
- Risks: very high cleanup and state-management complexity; shared global `dcn3_1_ip` is used to seed runtime state; teardown again destroys IRQs from inside a pipe loop; there is B0-specific PLL register remapping and temporary register defines in the header, signaling hardware-workaround debt; on non-FPU builds, DP1<->DP2 encoder switching explicitly degrades and asserts.
- Study notes: key routines for understanding behavior, not just object creation, are `dcn31x_populate_dml_pipes_from_context()`, `dcn31_populate_dml_pipes_from_context()`, `dcn31_validate_bandwidth()`, and `dcn31_update_dc_state_for_encoder_switch()`.
