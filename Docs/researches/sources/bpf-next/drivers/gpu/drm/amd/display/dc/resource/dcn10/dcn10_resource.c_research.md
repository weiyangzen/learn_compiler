# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c

Source group: `group-001440-ae73909db134`
Grouped report: `Docs/researches/groups/group-001440-ae73909db134_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c`
- Purpose: defines the first DCN-era resource pool, replacing DCE pipes with HUBP/DPP/OPP/OPTC/MPC/HUBBUB/DIO objects, integrating DML/bandwidth modeling, PP-SMU clock data, and richer plane/tiling validation.
- Important symbols/config: `dcn10_resource_construct()` is the central initializer; `res_cap`/`rv2_res_cap` choose 4-pipe vs 3-pipe layouts; `dcn10_res_pool_funcs` adds new hooks such as `patch_unknown_plane_state`, `get_vstartup_for_pipe`, and a secondary-pipe acquisition path for layered composition; `debug_defaults_drv` is far richer than DCE defaults and encodes many DCN workarounds.
- Dependencies: depends on DCN-specific block constructors (`dcn10_hubp_construct`, `dpp1_construct`, `dcn10_opp_construct`, `dcn10_timing_generator_init`, `dcn10_mpc_construct`, `hubbub1_construct`, `dcn10_dio_construct`, `dcn10_link_encoder_construct`) plus PP/DML helpers (`dml_init_instance`, `dcn_bw_update_from_pplib_*`, `dcn_validate_bandwidth`, `dcn_get_soc_clks`).
- Integration role: this file is the architectural pivot from DCE resource assembly to DCN pipeline assembly; it owns pipe harvesting, PP clock ingestion, hubbub-based DCC capability queries, MPO pipe allocation, GFX9 default tiling, and Raven/Raven2-specific workarounds in global validation and HW-sequencer creation.
- Risks: `dcn10_resource_destruct()` destroys IRQ service inside the per-pipe loop, another repeated-destroy pattern; link encoder creation validates HPD index but still assumes `channel - 1` is usable; global validation intentionally rejects multi-display MPO and certain 4K video-on-4K-desktop cases, so behavior is hardware-workaround-heavy rather than purely capability-driven.
- Study notes: focus on the resource-model differences, not just register tables: DCN introduces plane-local HUBP+DPP, shared MPC/HUBBUB, explicit DCC capability plumbing, and bandwidth handling tightly coupled to DML and PP clock tables.
