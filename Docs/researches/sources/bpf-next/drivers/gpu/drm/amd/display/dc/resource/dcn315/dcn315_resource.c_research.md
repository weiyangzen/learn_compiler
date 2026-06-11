# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c

Source group: `group-001443-52ccc7af65ea`
Grouped report: `Docs/researches/groups/group-001443-52ccc7af65ea_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c`
- Purpose: builds and tears down the DCN 3.1.5 display `resource_pool`, wiring fixed register maps, per-block constructors, bandwidth hooks, and ASIC capability defaults into the AMD DC core.
- Important symbols/config: large static register tables derived from `*_REG_LIST` macros; `res_cap_dcn31` advertises 4 pipes / 5 link encoders / 3 DSC / 1 DWB; `debug_defaults_drv`, `config_defaults`, and `panel_config_defaults` set driver defaults; `dcn315_res_pool_funcs` is the integration surface consumed by generic resource code.
- Creation path: `dcn315_resource_construct()` initializes caps, debug knobs, VM helper, PLL clock sources, DCCG, IRQ service, hubbub/DIO/HUBP/DPP/OPP/TG/PSR/Replay/ABM/MPC/DSC/DWB/MMHUBBUB/AUX/I2C, then delegates common audio/encoder setup to `resource_construct()`. `dcn315_create_resource_pool()` is the public entry point.
- Bandwidth/DML logic: `dcn315_populate_dml_pipes_from_context()` first delegates to `dcn31x_populate_dml_pipes_from_context()`, then forces immediate-flip assumptions, programs DSC input BPC, and applies custom DET/CRB allocation. `allow_pixel_rate_crb()` enables the special path only for 2-stream cases with at least one eDP stream, no scaling, and no MPO transition risk.
- Dependencies: heavily reuses DCN 3.0/3.1 building blocks (`dcn31_*`, `dcn30_*`, `dcn20_*`), DMUB services (`dmub_psr`, `dmub_replay`, `dmub_abm`), DML/FPU helpers, and generic `resource_*` / IRQ / BIOS / AUX / I2C layers.
- Risks: cleanup is manual and repetitive; `dal_irq_service_destroy(&pool->base.irqs)` sits inside the per-pipe loop, which is unusual and easy to regress. DET segment arithmetic mixes policy and hardware limits (`remaining_det_segs`, even-segment rounding, `MIN_RESERVED_DET_SEGS`) and is a likely bug surface for corner cases.
- Study notes: this file is the best reference for how pre-DCN32 resource pools are assembled with compile-time register offsets and how bandwidth policy is customized without changing the shared DML population helper.
