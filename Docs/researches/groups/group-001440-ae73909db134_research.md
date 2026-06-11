## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.c`
- Purpose: builds the DCE11.0 resource pool for Carrizo/Stoney-class display blocks, wiring register tables, object constructors, validation hooks, and teardown for timing generators, mem inputs, IPP/XFM/OPP, encoders, AUX/I2C, ABM/DMCU, clocks, IRQs, and optional underlay/FBC.
- Important symbols/config: `dce110_resource_construct()` is the top-level initializer; `dce110_res_pool_funcs` publishes the generation-specific callbacks; `carrizo_resource_cap`/`stoney_resource_cap`, `plane_cap`, `underlay_plane_cap`, `debug_defaults`, and `config_defaults` hardcode public capability and behavior defaults.
- Dependencies: relies heavily on shared DC core helpers such as `resource_construct`, `resource_map_pool_resources`, `resource_map_clock_resources`, `resource_build_info_frame`, `bw_calcs`, `bw_calcs_init`, and many DCE object constructors (`dce110_timing_generator_construct`, `dce_mem_input_construct`, `dce110_link_encoder_construct`, `dce110_aux_engine_construct`, etc.).
- Integration role: this file is the bridge from abstract `resource_pool`/`resource_funcs` to concrete DCE11 hardware instances; it also computes per-pipe PLL parameters in `dce110_resource_build_pipe_hw_param()`, enforces underlay-specific validation in `dce110_validate_surface_sets()`, and updates bandwidth data from PP clocks in `bw_calcs_data_update_from_pplib()`.
- Risks: many capabilities are literal constants rather than queried; link/AUX/HPD register selection uses transmitter/channel/hpd indexes that assume valid firmware topology; underlay setup performs direct power/timing programming in `dce110_acquire_underlay()` and has strict NV12-only placement rules; bandwidth logging compares against `dc->current_state` and assumes that state is initialized.
- Study notes: the file is a good reference for pre-DCN resource-pool architecture; compare `get_pixel_clock_parameters()` and `build_mapped_resource()` with later generations to see what logic stays shared versus what moves into newer pipe objects.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce110/dce110_resource.h`
- Purpose: exposes the DCE11.0 resource-pool API and a small amount of type glue to the rest of DC.
- Important symbols/config: `TO_DCE110_RES_POOL` casts from generic `resource_pool`; `struct dce110_resource_pool` is just a thin wrapper around `resource_pool`; exported entry points are `dce110_resource_build_pipe_hw_param()`, `dce110_create_resource_pool()`, and `dce110_find_first_free_match_stream_enc_for_link()`.
- Dependencies: includes `core_types.h` and forward-declares `struct dc`/`struct resource_pool`; consumers are expected to know the generic DC resource model.
- Integration role: this header lets other generations reuse DCE11 helpers, especially `dce110_resource_build_pipe_hw_param()` and the stream-encoder selection helper.
- Risks: the thin wrapper means almost all semantics live in the `.c`; callers must already respect generic pool lifetime and object ownership rules.
- Study notes: this header shows how AMD’s generation-specific resource files usually expose only constructor and helper entry points, keeping implementation detail private.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.c`
- Purpose: specializes the resource layer for DCE11.2/Polaris, expanding DCE11-style construction to six pipes and combo-PHY PLL routing while removing underlay handling.
- Important symbols/config: `dce112_resource_construct()`, `dce112_res_pool_funcs`, `polaris_10_resource_cap`, `polaris_11_resource_cap`, and `link_enc_feature` are the main hardware-shaping definitions; `find_matching_pll()` maps transmitters directly to PLL objects.
- Dependencies: reuses several DCE11 helpers, especially `dce110_resource_build_pipe_hw_param()` and `dce110_find_first_free_match_stream_enc_for_link()`, but swaps in DCE11.2-specific mem input, clock source, stream-encoder masks, and HW sequencer register lists.
- Integration role: `resource_map_phy_clock_resources()` is a key difference from DCE11.0, selecting a combo PHY PLL per transmitter for non-DP links while DP/virtual use a dedicated `dp_clock_source`; `bw_calcs_data_update_from_pplib()` also programs watermark ranges back into PP/SMU.
- Risks: the caps claim `num_pll = 8` with an in-code uncertainty comment, so model-to-hardware correspondence is not fully self-documented; validation is stricter than DCE11.0 (`plane_count > 1` rejected, all video planes rejected); PPLIB clock queries have fallback and partial-success paths that can diverge from latency-aware behavior.
- Study notes: the file is useful for seeing the transitional step from shared PLLs to transmitter-bound PLL assignment, and for observing how watermark-range notification enters the resource layer.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce112/dce112_resource.h`
- Purpose: publishes DCE11.2 constructor and validation entry points.
- Important symbols/config: exports `dce112_create_resource_pool()`, `dce112_validate_with_context()`, `dce112_validate_bandwidth()`, and `dce112_add_stream_to_ctx()`.
- Dependencies: only includes `core_types.h`; implementation details stay in the `.c`.
- Integration role: this header allows higher-level DC code or nearby generations to call DCE11.2-specific context assembly and bandwidth logic.
- Risks: `dce112_validate_with_context()` is declared here but not shown in the provided source, so its contract cannot be confirmed from this subset alone.
- Study notes: the extra declarations compared with `dce110_resource.h` suggest DCE11.2 started exposing more validation helpers directly to outside callers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.c`
- Purpose: constructs the DCE12.0/SOC15-era resource pool for Vega-class hardware, adding SOC base-address arithmetic, pipe harvesting support, newer IRQ service wiring, and optional OEM DDC service creation.
- Important symbols/config: `BASE`/`NBIO_BASE`/`MMHUB_BASE` macros convert per-block offsets into SOC15 MMIO addresses; `dce120_resource_construct()` is the main initializer; `res_cap`, `debug_defaults`, and `config_defaults` define visible capabilities; `dce121_res_create_funcs` selects alternate HW-sequencer register tables for VG20.
- Dependencies: reuses `dce112_validate_bandwidth()` and `dce112_add_stream_to_ctx()` rather than defining its own validation/add-stream path; uses `dal_irq_service_dce120_create`, `dce120_timing_generator_construct`, `dce120_mem_input_construct`, `dce112_i2c_hw_construct`, and link-service DDC creation.
- Integration role: handles SOC15 register topology, chooses valid pipes via `read_pipe_fuses()` on Vega20, builds combo PHY PLLs plus DP DTO, and optionally exposes an OEM I2C-backed DDC device through `pool->base.oem_device`.
- Risks: `dce120_resource_destruct()` destroys `pool->base.irqs` inside the per-pipe loop without nulling it, which is an obvious repeated-destroy hazard; in the harvested-pipe loop, error checks use `pool->base.ipps[i]`/`transforms[i]` after writing to `[j]`, so fuse-skipped cases can check the wrong slot; OPP creation failure logs an error but does not abort immediately.
- Study notes: this file is worth reading alongside DCE11.2 to see the SOC15 MMIO addressing shift and how harvested pipes are compacted from hardware instance index `i` into logical pipe index `j`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce120/dce120_resource.h`
- Purpose: provides the public constructor for DCE12.0 resource pools.
- Important symbols/config: only exports `dce120_create_resource_pool()`.
- Dependencies: includes `core_types.h` and forward-declares `struct dc`/`struct resource_pool`.
- Integration role: acts as a minimal entry point for generation selection elsewhere in the driver.
- Risks: all behavioral detail is hidden in the implementation, so consumers have no type-level visibility into DCE12-specific quirks.
- Study notes: this is the leanest style of generation header in this subset: constructor only, no helper reuse exposed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.c`
- Purpose: implements the older DCE6.x resource pools for several variants (`dce60`, `dce61`, `dce64`), including analog VGA paths, software I2C support, and generation-specific caps for pipe/audio/DDC counts.
- Important symbols/config: `res_cap`, `res_cap_61`, `res_cap_64` encode the SKU differences; `dce60_construct()`, `dce61_construct()`, and `dce64_construct()` are mostly parallel initializers; `link_enc_feature` limits HDMI pixel clock to 297 MHz and advertises HBR2/TPS3.
- Dependencies: depends on many DCE6-specific constructors (`dce60_timing_generator_construct`, `dce60_mem_input_construct`, `dce60_transform_construct`, `dce60_opp_construct`, `dce60_ipp_construct`) plus generic helpers from `dce100_resource.c` for validation and stream-to-context mapping.
- Integration role: sets up three PLL resources with special handling when an external DP clock source exists, creates both HW and SW I2C engines for each DDC line, and routes VGA connectors through analog stream/link encoder paths when `ENGINE_ID_DACA/DACB` is involved.
- Risks: large copy-pasted constructors for 6.0/6.1/6.4 raise drift risk; PLL allocation rules differ subtly by variant, especially comments about PLL0 being DP-only on 6.0/6.4; plane caps are restrictive (`fp16 = false`, no scaling), so callers must not assume later-generation flexibility.
- Study notes: this file shows the pre-DCE8 model clearly: more analog legacy handling, software I2C creation, and reuse of DCE11 object wrapper types around older hardware-specific constructors.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce60/dce60_resource.h`
- Purpose: declares constructors for the DCE6 family variants covered by the implementation file.
- Important symbols/config: exports `dce60_create_resource_pool()`, `dce61_create_resource_pool()`, and `dce64_create_resource_pool()`.
- Dependencies: only `core_types.h` plus forward declarations.
- Integration role: gives the ASIC-selection layer a single header for all DCE6.x entry points.
- Risks: the variant split is purely by constructor name; the type system does not distinguish the resulting pool capabilities.
- Study notes: the three exported constructors match the three large near-duplicate setup paths in the `.c`, which is useful when tracing ASIC family dispatch.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.c`
- Purpose: implements DCE8.x resource pools (`dce80`, `dce81`, `dce83`) with mostly the same architecture as DCE6.x but updated caps, timing-generator offsets, FP16 plane support, and DCE8-specific register tables.
- Important symbols/config: `res_cap`, `res_cap_81`, `res_cap_83` capture family differences; `debug_defaults` and `config_defaults` appear here but not in DCE6; `link_enc_feature` still caps HDMI at 297 MHz while enabling HBR2/TPS3.
- Dependencies: relies on DCE8 constructors (`dce80_timing_generator_construct`, `dce80_hw_sequencer_construct`) and shared DCE object constructors for mem input, stream encoder, AUX/I2C, ABM/DMCU, with generic validation borrowed from `dce100_resource.c`.
- Integration role: keeps the older “resource pool of independent blocks” pattern, adds SW I2C per DDC like DCE6, preserves VGA/analog encoder handling, and configures DP clock-sharing to be disabled.
- Risks: like DCE6, the three constructor variants are largely duplicated; DCE83’s PLL setup is especially constrained and changes depending on whether an external DP clock exists; stream/link encoder arrays include trailing special/zero slots, so engine-id assumptions matter.
- Study notes: compare against DCE6 to isolate what changed in DCE8: better plane format support, different timing-generator `dmif` offsets, and the appearance of explicit debug/check defaults.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dce80/dce80_resource.h`
- Purpose: declares constructors for the DCE8 family resource pools.
- Important symbols/config: exports `dce80_create_resource_pool()`, `dce81_create_resource_pool()`, and `dce83_create_resource_pool()`.
- Dependencies: only `core_types.h` and forward declarations.
- Integration role: supports ASIC-family dispatch into one of the three DCE8 setup paths.
- Risks: variant-specific capability differences are hidden behind identical return types.
- Study notes: this mirrors the DCE6 header structure, reinforcing the per-family/per-variant constructor pattern used before DCN.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.c`
- Purpose: defines the first DCN-era resource pool, replacing DCE pipes with HUBP/DPP/OPP/OPTC/MPC/HUBBUB/DIO objects, integrating DML/bandwidth modeling, PP-SMU clock data, and richer plane/tiling validation.
- Important symbols/config: `dcn10_resource_construct()` is the central initializer; `res_cap`/`rv2_res_cap` choose 4-pipe vs 3-pipe layouts; `dcn10_res_pool_funcs` adds new hooks such as `patch_unknown_plane_state`, `get_vstartup_for_pipe`, and a secondary-pipe acquisition path for layered composition; `debug_defaults_drv` is far richer than DCE defaults and encodes many DCN workarounds.
- Dependencies: depends on DCN-specific block constructors (`dcn10_hubp_construct`, `dpp1_construct`, `dcn10_opp_construct`, `dcn10_timing_generator_init`, `dcn10_mpc_construct`, `hubbub1_construct`, `dcn10_dio_construct`, `dcn10_link_encoder_construct`) plus PP/DML helpers (`dml_init_instance`, `dcn_bw_update_from_pplib_*`, `dcn_validate_bandwidth`, `dcn_get_soc_clks`).
- Integration role: this file is the architectural pivot from DCE resource assembly to DCN pipeline assembly; it owns pipe harvesting, PP clock ingestion, hubbub-based DCC capability queries, MPO pipe allocation, GFX9 default tiling, and Raven/Raven2-specific workarounds in global validation and HW-sequencer creation.
- Risks: `dcn10_resource_destruct()` destroys IRQ service inside the per-pipe loop, another repeated-destroy pattern; link encoder creation validates HPD index but still assumes `channel - 1` is usable; global validation intentionally rejects multi-display MPO and certain 4K video-on-4K-desktop cases, so behavior is hardware-workaround-heavy rather than purely capability-driven.
- Study notes: focus on the resource-model differences, not just register tables: DCN introduces plane-local HUBP+DPP, shared MPC/HUBBUB, explicit DCC capability plumbing, and bandwidth handling tightly coupled to DML and PP clock tables.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/resource/dcn10/dcn10_resource.h`
- Purpose: exposes the DCN1.0 resource-pool type and selected helper APIs used outside the implementation file.
- Important symbols/config: `TO_DCN10_RES_POOL` casts generic pools; `struct dcn10_resource_pool` wraps `resource_pool`; exports include `dcn10_create_resource_pool()`, `dcn10_find_first_free_match_stream_enc_for_link()`, `dcn10_get_vstartup_for_pipe()`, and `dcn10_get_default_tiling_info()`. It also exposes external DML model descriptors `dcn1_0_ip` and `dcn1_0_soc`.
- Dependencies: includes `core_types.h` and `dml/dcn10/dcn10_fpu.h`, which makes the DML coupling explicit at the header level.
- Integration role: this header surfaces both construction and a few DCN-only resource helpers needed by other parts of the display stack.
- Risks: the presence of external DML globals in the public header increases coupling between resource construction and the floating-point bandwidth model.
- Study notes: compared with DCE headers, this one signals the broader scope of DCN resource setup: more helper exports and direct linkage to the DML bandwidth model.
