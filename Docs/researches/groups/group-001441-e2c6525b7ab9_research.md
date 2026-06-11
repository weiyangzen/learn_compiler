## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.c`
- Purpose: DCN2.0 resource-pool implementation for Navi10/Navi12/Navi14 display hardware. It wires register tables, per-block constructors, bandwidth validation, pipe/DSC allocation, and `resource_pool` callbacks into one backend.
- Important symbols/config: large register-table macros (`SR`, `SRI`, `NBIO_SR`, `MMHUB_SR`) populate static register/shift/mask structs for clocks, DPP/IPP/OPP, HUBP/HUBBUB, MPC, DSC, TG, AUX/I2C, link encoders, DCCG, DWB/MMHUBBUB, panel control, and VMID. `res_cap_nv10` vs `res_cap_nv14` select 6-pipe vs 5-pipe topologies. `debug_defaults_drv` and `config_defaults` set driver defaults such as DCC enabled, DML1 path, fast update, split policy, and clock-request behavior.
- Core lifecycle: `dcn20_resource_construct()` sets `dc->caps`, initializes VM helper and SOC/IP bounding boxes, creates clocks/DCCG/DMCU/ABM/SMU, instantiates per-pipe hardware blocks, calls generic `resource_construct()`, then installs HW sequencer and optional OEM I2C DDC service. `dcn20_resource_destruct()` tears the pool back down and frees all dynamically allocated subobjects.
- Bandwidth/integration role: `dcn20_build_mapped_resource()`, `dcn20_add_stream_to_ctx()`, `dcn20_remove_stream_from_ctx()`, `dcn20_fast_validate_bw()`, and `dcn20_validate_bandwidth()` bridge generic DC state management to DML/DCN2 rules. `get_pixel_clock_parameters()` and `dcn20_build_pipe_pix_clk_params()` derive encoder/controller/pixel-rate programming inputs, including ODM/MPC split effects and 3D timing doubling.
- Resource allocation logic: DSC management is explicit (`dcn20_acquire_dsc()`, `dcn20_release_dsc()`, `dcn20_add_dsc_to_stream_resource()`), and split helpers (`dcn20_split_stream_for_odm()`, `dcn20_split_stream_for_mpc()`, `dcn20_find_secondary_pipe()`, `dcn20_merge_pipes_for_validate()`) mutate `pipe_ctx` graphs for ODM/MPC topology changes during validation.
- Dependencies: relies heavily on lower-level constructors and shared helpers from `resource.c`, DCN10/DCN20 block implementations, DML FPU helpers (`dcn20_fpu_*`), SMU/PP hooks, BIOS/link service, IRQ service, and VM helper initialization.
- Risks/study notes: many creator functions index static arrays by external `inst`/`eng_id` without local bounds checks; the code is sensitive to enum-to-index matching. Validation mutates `context->res_ctx` in place, so callers must treat it as stateful. `dal_irq_service_destroy()` sits inside a per-pipe teardown loop, which is safe only because it nulls the pointer after first destroy. The split/merge logic is the highest-value study area because it couples DML outputs, DSC assignment, and pipe graph rewrites.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn20/dcn20_resource.h`
- Purpose: public interface for the DCN2.0 resource backend.
- Important symbols/config: `TO_DCN20_RES_POOL()` provides the typed cast from generic `resource_pool`; `struct dcn20_resource_pool` is just a thin wrapper around `resource_pool`.
- Exported data: exposes mutable DML/IP/SOC globals (`dcn2_0_ip`, `dcn2_0_nv14_ip`, `dcn2_0_soc`, `dcn2_0_nv14_soc`, `dcn2_0_nv12_soc`) used when constructing bandwidth models.
- Exported APIs: creation/destruction helpers for most DCN2 blocks, bandwidth validation entry points, DSC acquire/release helpers, pipe split helpers, pixel clock parameter builder, and stream-to-context mapping helpers.
- Integration role: this header is the shared contract reused by later generations (`dcn201`, `dcn21`, `dcn30`) for common DCN2-era helpers rather than duplicating signatures.
- Dependencies: includes `core_types.h` plus `dml/dcn20/dcn20_fpu.h`, so users inherit DML-facing types such as `display_e2e_pipe_params_st`.
- Risks/study notes: the header exposes a broad helper surface and mutable global model structs, which increases coupling between generations and makes ABI assumptions around DML structs visible outside the implementation file.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.c`
- Purpose: DCN2.01 resource backend for the smaller “cyan_skillfish” class hardware, with a reduced display pipeline and no DSC/DWB support.
- Important symbols/config: local `dcn201_ip` and `dcn201_soc` hardcode the DML IP parameters and SOC clock states; `res_cap_dnc201` defines a 2 TG / 2 OPP / 4 plane / 2 PLL / 0 DSC / 0 DWB topology. `debug_defaults_drv` disables DMCU, WM-range programming, and enables tri-buffering.
- Core lifecycle: `dcn201_resource_construct()` sets caps, creates two clock sources plus DP DTO, DCCG, four HUBP/IPP/DPP pipes, two OPP/TG blocks, AUX/I2C, MPC, HUBBUB, DIO, then delegates audio/stream-encoder/HW-seq setup to generic `resource_construct()`. `dcn201_resource_destruct()` mirrors teardown.
- Reuse/integration: the backend deliberately reuses many DCN2 helpers: bandwidth validation (`dcn20_validate_bandwidth`), stream add/remove (`dcn20_add_stream_to_ctx`, `dcn20_remove_stream_from_ctx`), plane-state patching, MCIF params, and common DML pipe population. Only the generation-specific constructors and register tables are specialized.
- Dependencies: depends on DCN201-specific block constructors (`dcn201_*`) plus several DCN20/DCN10 shared components, DCE audio/clock/AUX/I2C, and DML FPU writeback helper `dcn201_populate_dml_writeback_from_context_fpu`.
- Risks/study notes: `dcn201_link_encoder_create()` indexes `link_enc_regs` by `enc_init_data->transmitter` directly, unlike DCN20/DCN21 which explicitly map transmitters; correctness depends on enum values lining up with the 2-entry array. As in other files, IRQ destruction is inside a per-pipe loop. The hardcoded DML tables are important because there is no SMU-driven bounding-box update path here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn201/dcn201_resource.h`
- Purpose: minimal public header for the DCN2.01 resource pool.
- Important symbols/config: defines four `RRDPCS_PHY_DP_TX_PSTATE_*` constants and the `TO_DCN201_RES_POOL()` cast helper.
- API surface: only exposes `struct dcn201_resource_pool` and `dcn201_create_resource_pool()`.
- Integration role: keeps the DCN201 backend mostly private; unlike DCN20/DCN30 headers, helper functions stay internal to the `.c` file.
- Dependencies: only includes `core_types.h`, so consumers do not pull in DML helper types through this header.
- Risks/study notes: the DP TX power-state constants are magic values here with no visible users in this subset, so their semantics must be confirmed elsewhere before changing them.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.c`
- Purpose: DCN2.1 resource backend for Renoir-class APUs, adding pipe-fuse handling, DMUB-backed PSR/ABM fallback, and a bandwidth path that can prefer self-refresh-friendly states.
- Important symbols/config: `res_cap_rn` defines 4 pipes / 5 stream encoders / 3 DSC / 1 DWB / 16 VMIDs. `debug_defaults_drv` enables DMUB command tables, sanity checks, max-LB, USB-C PHY reset workaround, and APU-oriented defaults. `panel_config_defaults` enables PSR/ILR by default.
- Core lifecycle: `dcn21_resource_construct()` reads pipe fuses via `CC_DC_PIPE_DIS`, sets APU/display caps, creates up to five clock sources, DCCG, optional DMCU or DMUB PSR path, ABM, SMU interface, DML instance, IRQs, and only instantiates non-fused pipes while remapping them into compact logical slots.
- Bandwidth/integration role: `dcn21_fast_validate_bw()` extends the DCN20 validation flow by retrying DML with `dm_allow_self_refresh` when higher-performance p-state switching is unsupported. `dcn21_validate_bandwidth()` wraps the FPU path. `dcn21_update_bw_bounding_box()` hooks generation-specific SMU/clock data back into DML.
- Shared logic reuse: still uses DCN20 helpers for stream add/remove, DSC assignment, pipe merge/split, release, MCIF arb params, default tiling, and DSC validation; the file mainly specializes constructors, caps, DML policy, and panel/DMUB behavior.
- Dependencies: DCN21 block constructors, DML/DCN20 FPU helpers, DMUB ABM/PSR modules, VM helper, DCN20 DSC/HUBBUB/OPP helpers, and shared resource-layer utilities.
- Risks/study notes: logical pipe indices diverge from hardware instance numbers after fuse filtering, so debugging requires tracking both `i` and compacted `j`. `dcn21_patch_unknown_plane_state()` silently enables DCC/meta pitch only when the debug knob still allows DCC. IRQ teardown is again inside a pipe loop. The DMCU-vs-DMUB split is a key behavioral branch for suspend/panel features.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn21/dcn21_resource.h`
- Purpose: public interface for the DCN2.1 resource backend.
- Important symbols/config: `TO_DCN21_RES_POOL()` cast helper and extern declarations for mutable DML model globals `dcn2_1_ip` and `dcn2_1_soc`.
- API surface: exposes `dcn21_create_resource_pool()` and the specialized `dcn21_fast_validate_bw()` entry point with the extra `allow_self_refresh_only` switch.
- Integration role: this is the point where callers can opt into the DCN2.1-specific validation behavior instead of generic DCN20 validation.
- Dependencies: only `core_types.h`; DML types appear through function signatures.
- Risks/study notes: exposing `dcn2_1_ip`/`dcn2_1_soc` as extern mutable objects means runtime code can patch global bandwidth state, so changes are process-global rather than pool-local.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.c`
- Purpose: DCN3.0 resource backend for Navi2x-class hardware, combining richer pipeline blocks (VPG/AFMT, MPC 3D LUTs, per-pipe ABM), DMUB panel features, more advanced DML validation, and bandwidth bounding-box updates.
- Important symbols/config: `res_cap_dcn3` exposes 6 pipes, 6 DSCs, 1 DWB, 16 VMIDs, and 3 MPC 3D LUT resources. `debug_defaults_drv` disables DMCU, enables DMUB command tables, max-LB, FAMS-related options, and uses dynamic split policy. `panel_config_defaults` enables PSR defaults.
- Core lifecycle: `dcn30_resource_construct()` validates pipe fuse recipes, initializes caps including MALL/cursor cache sizes and LTTPR VBIOS flags, creates six clock sources plus DP DTO, DCCG, DML instance, IRQs, HUBBUB, DIO, HUBP/DPP/OPP/TG blocks, DMUB PSR, per-pipe ABM, MPC/DSC, DWB/MMHUBBUB, AUX/I2C, then generic resource/audio/encoder setup and optional OEM I2C DDC service.
- Bandwidth/integration role: `dcn30_internal_validate_bw()` is the central mutating validator. It merges old splits, asks DML for a voltage level, optionally retries with self-refresh-only policy, applies ODM/MPC split decisions (including 4-way splits), repopulates DML pipes when topology changes, and validates DSC counts. `dcn30_validate_bandwidth()` adds WM/DLG calculation in programming mode. `dcn30_update_bw_bounding_box()` rebuilds DML SOC states from runtime SMU clock tables.
- Extra resource management: `dcn30_stream_encoder_create()` builds stream encoders with dedicated VPG and AFMT subobjects. `dcn30_acquire_post_bldn_3dlut()` / `dcn30_release_post_bldn_3dlut()` manage scarce MPC LUT/shaper pairs and annotate RMU mux state. `dcn30_set_mcif_arb_params()` and `dcn30_calc_max_scaled_time()` implement DCN3 writeback arbitration math for packed 32/64bpp outputs.
- Dependencies: DCN30-specific HUBP/HUBBUB/MPC/DPP/OPP/TG/DCCG/VPG/AFMT/link encoders, DML 3.0 FPU helpers, DMUB ABM/PSR, link service, SOC BB helpers, VM helper, and shared DCN20 DSC/resource utilities.
- Risks/study notes: this file mutates `context->res_ctx`, `context->bw_ctx.dml`, and global DML SOC/IP tables aggressively; call ordering matters. Fuse handling only accepts recipes `0` or `0x3e`, otherwise it forces single-pipe fallback. FAMS helpers assume a single-stream context and specific VRR constraints. IRQ teardown is still embedded in a pipe loop. For study, the most important paths are `dcn30_internal_validate_bw()`, `dcn30_update_bw_bounding_box()`, and 3D LUT acquisition because they capture the main DCN3 behavioral deltas.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn30/dcn30_resource.h`
- Purpose: public header for the DCN3.0 resource backend and its extended validation/bandwidth helper surface.
- Important symbols/config: `TO_DCN30_RES_POOL()` cast helper and externs for `dcn3_0_ip` / `dcn3_0_soc`.
- API surface: exports creation, bandwidth validation, DML pipe/writeback population, WM/DLG calculation, SOC-for-WM updates, post-blend 3D LUT acquire/release, MCIF arbitration helpers, stream-to-context addition, bandwidth bounding-box updates, and FAMS/mclk-switch support helpers.
- Integration role: this header exposes far more generation-specific policy than earlier headers, reflecting that DCN3 callers need direct access to validation, watermark, and firmware-assisted memory-clock logic.
- Dependencies: only `core_types.h`, but signatures expose DML and clock-bandwidth types from the wider display stack.
- Risks/study notes: the large API surface couples external code to DCN3 bandwidth internals and firmware-policy decisions; the exported FAMS and bounding-box functions are especially stateful and should be treated as part of the validation pipeline, not standalone utilities.
