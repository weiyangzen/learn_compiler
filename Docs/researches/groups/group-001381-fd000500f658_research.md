## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr.c`
Raven/DCN1 clock-manager implementation. Core logic is `rv1_update_clocks()`, which compares requested `dc_clocks` against cached state, coordinates RV SMU callbacks for `fclk`/`dcfclk`/deep-sleep limits, and calls `ramp_up_dispclk_with_dpp()` to sequence `dispclk`, `dppclk`, and `dprefclk` safely during bandwidth prepare/optimize transitions. Important details are the `safe_to_lower` gate, `rv1_determine_dppclk_threshold()`’s two-step thresholding around `max_supported_dppclk_khz`, and constructor setup of BIOS-derived `dentist_vco_freq_khz`, DFS-bypass capability, and spread-spectrum state; risk is high sequencing complexity and reliance on optional SMU hooks plus DPP divide-by-2 behavior staying aligned with hardware expectations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr.h`
Small public header exposing `rv1_clk_mgr_construct()`. Its integration role is just wiring a `dc_context`, `clk_mgr_internal`, and `pp_smu_funcs` into the RV1 implementation; study note is that all real behavior lives in the `.c` file, and the end-comment guard name does not match the macro exactly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr_clk.h`
Placeholder header with only an include guard. No symbols or configuration are defined here, so its current role is structural only; risk is that it suggests an intended RV1 clock-specific API that was never populated.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr_vbios_smu.c`
Low-level RV1 SMU mailbox path for programming `dispclk`. `rv1_smu_wait_for_response()` polls MP1 response register `C2PMSG_91`, `rv1_vbios_smu_send_msg_with_param()` writes parameter/message registers `83/67`, and `rv1_vbios_smu_set_dispclk()` converts kHz to MHz, returns the actual programmed rate, and updates DMCU PSR wait-loop timing if needed. Dependencies are `reg_helper`, `clk_mgr_internal`, DMCU hooks, and hardcoded MP1 register offsets; main risk is minimal recovery beyond `ASSERT(result == OK)`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv1_clk_mgr_vbios_smu.h`
Prototype header for RV1 SMU `dispclk` programming. Integration is direct: `rv1_clk_mgr.c` installs `rv1_vbios_smu_set_dispclk` in `clk_mgr_internal_funcs`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv2_clk_mgr.c`
RV2 variant that reuses all RV1 policy via `rv1_clk_mgr_construct()` but overrides the internal clock-setting hooks. `rv2_clk_internal_funcs` swaps in `dce112_set_dispclk` and `dce112_set_dprefclk`, so the integration difference is transport/programming path, not policy; risk is inherited RV1 behavior being assumed valid for RV2 except for those function pointers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn10/rv2_clk_mgr.h`
Constructor declaration for the RV2 wrapper. This file is only interface glue.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.c`
Main DCN2/Navi10 clock manager. It defines register/mask tables, `dentist_get_did_from_divider()`, DPP DTO update helpers, and `dcn20_update_clocks_update_dentist()` which programs dentist dividers and handles the special “divider 127” corruption workaround by manipulating OTG FIFO error detection and pixel add/drop paths. `dcn2_update_clocks()` is the policy center: it tracks display count, DCF/deep-sleep/SOC/UCLK/P-state support, voltage requests through `pp_smu->nv_funcs`, DISP/DPP hard-min voltage level selection, dentist/DTO ordering, PSR wait-loop updates, plus FPGA and hardware-readback variants; study note is that later generations reuse these DTO/dentist helpers heavily, and risk is high due to many ordering-sensitive side effects across SMU, DCCG, stream encoders, and debug overrides.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn20/dcn20_clk_mgr.h`
Public API surface for DCN2 helpers. Important exports are `dcn2_update_clocks()`, FPGA path, dentist/DTO helpers, constructor, `dcn2_get_clock()`, and readback; its integration role is as a shared utility header for later DCN2.x/DCN3 code.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.c`
DCN2.01 clock manager for a simpler integrated path. It keeps the DCN2 dentist/DTO sequencing via `dcn20_update_clocks_update_dpp_dto()` and `dcn20_update_clocks_update_dentist()`, but `dcn201_update_clocks()` mostly updates cached clocks locally without the richer NV SMU voltage/pstate handshake used in `dcn20_clk_mgr.c`. Constructor logic reads `dprefclk` and VCO directly from `CLK4_*` registers, seeds max supported DPP/DISP values to 1.2 GHz, and optionally enables DFS bypass from BIOS capability flags; risk is fewer safeguards and more fixed assumptions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn201/dcn201_clk_mgr.h`
Constructor-only interface for the DCN2.01 manager. No extra policy symbols are exposed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr.c`
Renoir/DCN2.1 clock manager with APU-specific power and watermark handling. Key pieces are `rn_get_active_display_cnt_wa()` for the HDMI/TMDS display-off workaround, `rn_update_clocks()` for low-power vs mission-mode transitions and SMU programming of DCF/DPP/DISP/PHY clocks, `rn_update_clocks_update_dpp_dto()` which uses actual DPP instances from the resource pool, and `build_watermark_ranges()`/`rn_notify_wm_ranges()` that translate bandwidth tables into SMU watermark range sets. Constructor logic selects watermark tables by memory type/platform variant, reads SMU version and retraining capability, populates BW params from SMU DPM tables when available, and enables 48 MHz TMDS refclk powerdown on newer firmware; risks are workaround-heavy branching, zero-clock clamping that can hide upstream bugs, and strong dependence on SMU firmware behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr.h`
Renoir-specific interface header. It exposes external watermark tables, the constructor, and a tiny `rn_clk_registers` stub used for clock-register bookkeeping; study note is that this header is partly interface and partly data-source declaration for watermark configuration.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr_vbios_smu.c`
Renoir SMU mailbox implementation. `rn_vbios_smu_send_msg_with_param()` handles the MP1 register protocol with timeout reporting through `dm_helpers_smu_timeout`, and the exported helpers wrap firmware commands for SMU version, DISP/DPP/DCF/PHY clock control, display-count based power state, 48 MHz TMDS refclk powerdown, PME workaround, and periodic retraining capability. Important risk points are hardcoded message IDs/version gates, negative return values on busy/failure that callers may not fully validate, and assertions that PMFW returns clocks not below the request.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn21/rn_clk_mgr_vbios_smu.h`
Prototype header for the Renoir SMU helpers. It defines the callable firmware-control surface used by `rn_clk_mgr.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dalsmc.h`
Temporary protocol header for the DCN3 DAL-SMC message ABI. It defines `DALSMC_VERSION`, response codes, and message IDs for version queries, DRAM table transfer, hard min/max frequency control, DPM queries, display count, MALL refresh, DF C-state allow, PME, and SmartAccess; binary compatibility matters here, so stale constants would break runtime SMU communication without compile errors.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.c`
Main DCN3 clock manager for SMU11-style DAL-SMC parts. `dcn3_init_clocks()` probes SMU presence/version, validates driver/message headers, queries DPM levels for DCF/DTB/SOC/DISP/DPP/PHY/UCLK into `bw_params`, and builds watermark ranges; `dcn3_update_clocks()` then drives display count, DCF/deep-sleep/UCLK/P-state policy, sets hard minimums for PP clocks through generic SMU messages, and reuses DCN2 dentist/DTO programming. Constructor setup includes register tables, VCO calculation from PLL registers, GPU-memory allocation for the watermark table, and BW-param allocation; study note is that this file marks the transition to a more generic per-`PPCLK_e` SMU contract, with risk around optional-SMU fallback behavior and TODO-grade boot `dprefclk` discovery.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr.h`
DCN3 header that mixes public prototypes with fallback register-field definitions. It is integration glue for constructors and SMU/DENTIST support, but the embedded register macros are ABI-sensitive and can drift from generated headers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr_smu_msg.c`
Generic DAL-SMC transport and wrapper layer. `dcn30_smu_send_msg_with_param()` uses fixed `DAL_MSG/ARG/RESP` MMIO addresses, polls for completion, logs/traces latency, and underpins wrappers for version checks, watermark table transfer, hard min/max setting, DPM queries, deep-sleep DCEFCLK, display count, MALL refresh, external DF C-state allow, and PME workaround. Integration role is foundational for `dcn30_clk_mgr.c`; main risk is that failure handling usually degrades to `false`/0, leaving policy code to detect silent misprogramming.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_clk_mgr_smu_msg.h`
Function declarations for the DCN3 DAL-SMC transport. Good study entry point for the firmware operations the manager expects.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30_smu11_driver_if.h`
SMU11 driver-interface ABI definitions. Important symbols are `SMU11_DRIVER_IF_VERSION`, `PPCLK_e`, `WatermarkRowGeneric_t`, `WatermarksExternal_t`, and table IDs like `TABLE_WATERMARKS`; this file is a binary contract with PMFW, so field order/width changes are high-risk.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr.c`
Very small adapter exposing SmartMux switching through the clock manager API. `dcn30m_set_smartmux_switch()` just converts `clk_mgr` to `clk_mgr_internal` and forwards to the SMU-message helper.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr.h`
Header for the SmartMux adapter. Only exports `dcn30m_set_smartmux_switch()`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr_smu_msg.c`
Dedicated DAL-SMC wrapper for `DALSMC_MSG_SmartAccess`. It duplicates the wait/send mailbox pattern from the main DCN30 SMU transport, then exposes `dcn30m_smu_set_smart_mux_switch()` returning the SMU response. Risk is code duplication: transport fixes in `dcn30_clk_mgr_smu_msg.c` must be mirrored here manually.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn30/dcn30m_clk_mgr_smu_msg.h`
Prototype header for the SmartMux SMU call. Narrow interface, no extra state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/dcn301_smu.c`
VanGogh SMU mailbox implementation using MP1 registers rather than DAL-SMC. It exports helpers for SMU version, DISP/DPREF/DPP/DCF clocks, deep-sleep DCF, display idle optimization, PME workaround, DRAM address setup, and DPM/WM table transfers; `dcn301_smu_send_msg_with_param()` performs polling and timeout logging through `dm_helpers_smu_timeout`. Integration is shared with `vg_clk_mgr.c`; risk is loose error propagation and partially undefined firmware-side semantics for idle optimization bits.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/dcn301_smu.h`
VanGogh PMFW ABI header. It defines DPM-table structures (`vg_dpm_clocks`, `df_pstate_t`, `vcn_clk_t`), watermark layout, transfer-table IDs, and `display_idle_optimization_u`; as with other SMU headers, correctness depends on matching the firmware binary layout exactly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/vg_clk_mgr.c`
VanGogh clock manager. `vg_update_clocks()` controls low-power display-idle optimization, DCF/deep-sleep minima, DPP/DISP clock ordering, and DTO updates; the file also contains boot register dump helpers, watermark-range construction/notification, SMU DPM-table fetch into framebuffer memory, and `vg_clk_mgr_helper_populate_bw_params()` which derives BW tables from SMU clocks plus BIOS memory info. Constructor logic allocates framebuffer-backed watermark and DPM buffers with dummy fallbacks, reads SMU version/VCO, chooses DDR4 vs LPDDR5 watermark tables, records boot snapshot, populates BW params, and frees temporary DPM memory; risks are dummy-table fallback masking failures and subtle watermark-field semantics that deserve cross-checking.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn301/vg_clk_mgr.h`
VanGogh-specific wrapper header. It defines `clk_mgr_vgh`, which extends `clk_mgr_internal` with an SMU watermark buffer handle, and exports constructor/destructor plus external watermark tables.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_clk_mgr.c`
DCN3.1/Yellow Carp clock manager with added z-state and DTBCLK policy. `dcn31_update_clocks()` toggles z-state support and DTBCLK through SMU, manages low-power display-idle optimization with S0i2 readiness, updates DCF/DPP/DISP clocks, wraps `dispclk` changes with `dcn31_disable_otg_wa()`, reuses DCN20 DTO helpers, and finally notifies DMCUB of the new clock set. Constructor allocates framebuffer watermark/DPM buffers, reads SMU version/VCO, chooses DDR5/LPDDR5 watermark tables, optionally fetches and logs SMU DPM tables when `pstate_enabled`, and populates BW params; risks are workaround-heavy live-pipe manipulation and potential display-count overcounting from combined stream/link scans.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_clk_mgr.h`
Public header for DCN3.1 clock manager state and APIs. It defines `clk_mgr_dcn31` plus its SMU watermark buffer wrapper, and exports init/update/construct/destroy and DTB ref-frequency accessors.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.c`
DCN3.1 SMU mailbox layer. It adds message support for watermark/DPM table transfer, display idle optimization, DTB/DPREF frequency queries, z-state allow/disallow, and DTBCLK enable, while most helpers short-circuit if SMU is absent or `pstate_enabled` is false. `dcn31_smu_send_msg_with_param()` special-cases watermark-transfer failure to log rather than hard-assert, but otherwise uses the familiar poll/write/poll MP1 flow; risk is mixed return conventions and behavior gates controlled by debug flags.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn31/dcn31_smu.h`
Embedded PMFW driver-interface header for DCN3.1. It defines the large ABI surface: watermark row/table types, DPM clock tables, custom DPM/metrics structs, WCK ratios, transfer-table IDs, and SMU helper prototypes for clock, watermark, z-state, and DTB operations. Study note: this file is both protocol contract and local substitute for external firmware headers, so it is a high-risk synchronization point with PMFW.
