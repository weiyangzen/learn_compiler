## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.h`
- Purpose: public internal header for the DCN3.5 display clock manager. It defines the per-ASIC manager wrapper and the SMU watermark/SS metadata carried by that manager.
- Important symbols:
  - `NUM_CLOCK_SOURCES 5` sizes the spread-spectrum table.
  - `struct dcn35_smu_watermark_set` pairs a GPU-memory watermark buffer with its `large_integer` MC address.
  - `struct dcn35_ss_info_table` stores one divider plus per-clock-source SS percentages.
  - `struct clk_mgr_dcn35` extends `clk_mgr_internal` with the SMU watermark set.
- Dependencies: `clk_mgr_internal.h` plus forward-declared `dc_context`, `dc_state`, `pp_smu_funcs`, `dccg`, `dcn35_watermarks`.
- Integration role: declaration point for DCN3.5/DCN3.51 construction, init/update, destroy, clock-state comparison, and the `dcn35_disable_otg_wa` helper used by later generations.
- Risks: this header exposes two constructor variants (`dcn35_*` and `dcn351_*`) but the data-layout differences live elsewhere; callers must pair the correct constructor with the correct PMFW table definition.
- Study notes: `dcn35_disable_otg_wa` is the only explicitly exported workaround hook here, which signals cross-file coupling into update sequencing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.c`
- Purpose: SMU/PMFW message transport and command wrappers for DCN3.5 display clocks.
- Important symbols/configuration:
  - Hardcoded MP1 base segments and `REG()` macros map SMU mailbox registers.
  - `VBIOSSMC_MSG_*` constants define the DCN3.5 command surface: clock programming, watermark/DPM table transfers, idle optimization, Z-state control, IPS query/exit, host-router BW notification.
  - `dcn35_smu_wait_for_response()` polls `MP1_SMN_C2PMSG_91` until it is not `VBIOSSMC_Status_BUSY`.
  - `dcn35_smu_send_msg_with_param()` is the core transaction helper: clear response, write arg, write msg ID, poll, then return `MP1_SMN_C2PMSG_83`.
- Dependencies: `core_types.h`, `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, `dcn35_smu.h`, MP register offset/mask headers, logger macros.
- Integration role: backend used by the DCN3.5 clock manager to program `dispclk`, `dppclk`, `dcfclk`, deep-sleep DCFCLK, DPREFCLK, DTBCLK, watermark table addresses/transfers, and power-management flags.
- Risks:
  - The file explicitly says the MP base/header definitions are temporary, so register mapping drift is a real ABI risk.
  - Error handling is assert-heavy; many failures log and continue rather than surfacing structured status.
  - Mailbox waits can stretch indefinitely when `debug.disable_timeout` is set.
  - Several interfaces round requested KHz up to MHz, so PMFW-visible requests are coarser than software-visible clocks.
  - `dcn35_smu_set_zstate_support()` always sends `VBIOSSMC_MSG_AllowZstatesEntry`, including the “disallow” case, so semantics depend entirely on the parameter bitmask.
  - `dcn35_smu_notify_host_router_bw()` truncates `bw_kbps` to 16-bit Mbps.
- Study notes: unlike `REG_WAIT`, the helper watches for “non-busy” rather than a fixed value, which is why this file bypasses the usual register-wait macros.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_smu.h`
- Purpose: local PMFW driver-interface header for DCN3.5/DCN3.51, including DMA table layouts and SMU wrapper prototypes.
- Important symbols/configuration:
  - `PMFW_DRIVER_IF_VERSION 4`.
  - Watermark ABI: `WatermarkRowGeneric_t`, `Watermarks_t`, `WM_CLOCK_e`, `NUM_WM_RANGES`.
  - DPM ABI: `DpmClocks_t_dcn35` and `DpmClocks_t_dcn351`; the latter splits VCN clocks into `VClocks0/1` and `DClocks0/1`.
  - Table IDs such as `TABLE_WATERMARKS 1` and `TABLE_DPMCLOCKS 4`.
  - `display_idle_optimization_u` packs the idle-optimization bitfields sent to PMFW.
- Dependencies: `os_types.h`; external users also need `large_integer` and `enum dcn_zstate_support_state`.
- Integration role: shared ABI contract for GPU-memory watermark/DPM transfers and the typed front door for the wrappers implemented in `dcn35_smu.c`.
- Risks:
  - `#ifndef PMFW_DRIVER_IF_H` means include order can suppress these definitions if another PMFW header already defined that guard.
  - The comment says some content was copied and “may not be correct”; layout drift would corrupt DMA table interpretation.
  - The DCN35/DCN351 DPM structs differ materially, so using the wrong one is a binary-layout bug, not a compile-time bug.
- Study notes: this is effectively an embedded firmware ABI header, not just a C API header; field order and widths matter.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dalsmc.h`
- Purpose: message-ID and response-code header for the DCN4.01 DAL-to-SMU protocol.
- Important symbols/configuration:
  - `DALSMC_VERSION 0x1`.
  - `DALSMC_Result_*` response constants.
  - `DALSMC_MSG_*` IDs for version checks, table transfers, hard-min/max programming, DPM queries, display count, P-state control, CAB, DRR indication, active/idle/SubVP hardmins, UMC-channel query.
  - `FclkSwitchAllow_e`.
- Dependencies: none in this file.
- Integration role: authoritative message-number table used by the DCN401 SMU message transport.
- Risks: this is protocol ABI, so any mismatch with PMFW breaks command dispatch silently at runtime.
- Study notes: compared with DCN35/DCN42, DCN401 exposes a richer DALSMC interface for DPM introspection and separate active/idle/SubVP hardmins.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`
- Purpose: full DCN4.01 clock-manager policy engine. It discovers PMFW clock states, computes watermark ranges, builds ordered update sequences, executes SMU/DCCG/DMCU actions, and owns clock-manager lifetime.
- Important symbols/configuration:
  - Register tables: `clk_mgr_regs_dcn401`, `clk_mgr_shift_dcn401`, `clk_mgr_mask_dcn401`.
  - Capability helpers: `dcn401_is_ppclk_dpm_enabled()`, `dcn401_is_ppclk_idle_dpm_enabled()`, `dcn401_is_df_throttle_opt_enabled()`.
  - DPM discovery: `dcn401_init_single_clock()` and `dcn401_get_memclk_states_from_smu()`.
  - Watermarks: `dcn401_build_wm_range_table()` and `dcn401_notify_wm_ranges()`.
  - Update orchestration: `dcn401_build_update_bandwidth_clocks_sequence()`, `dcn401_build_update_display_clocks_sequence()`, `dcn401_execute_block_sequence()`.
  - Clock-programming helpers: `dcn401_set_hard_min_by_freq_optimized()` and dentist/DTO update functions.
  - Construction/destruction: `dcn401_clk_mgr_construct()` allocates `bw_params` plus a GPU watermark table buffer.
- Dependencies: DCCG, legacy clock-manager helpers (`dcn20`, `dce100`, `dcn31`, `dcn32`), SMU message layer, BIOS spread-spectrum hooks, DM helpers, link service, DMCU, state/resource helpers, driver-if definitions.
- Integration role: this is the top-level adapter between `dc_state` bandwidth results and hardware/firmware state. It updates hardmins, DCF deep sleep, UCLK/FCLK P-state policy, DTB reference clock, DPP DTOs, DISPCLK dentist programming, PSR wait loops, and debug logging.
- Risks:
  - `DCN401_CLK_MGR_MAX_SEQUENCE_SIZE` is fixed at 30; sequence builders assume it is sufficient.
  - Several FCLK P-state message paths are commented out as unsupported, so FCLK handling is intentionally asymmetric versus UCLK.
  - `dcn401_are_clock_states_equal()` ignores some fields updated elsewhere, such as DTB, idle clocks, and SubVP-prefetch clocks.
  - Watermark notification only sends `WmSetting` and `Flags`, so the effective PMFW format is much thinner than earlier watermark structs.
  - `dcn401_set_hard_min_by_freq_optimized()` relies on returned-unit behavior from PMFW being consistent with its KHz comparisons.
- Study notes:
  - The update path is intentionally split into bandwidth clocks first, then display clocks.
  - Ordering is carefully tuned to avoid underflow: when lowering DPP clocks it updates DTOs before lowering ref clocks; when raising, it does the reverse.
  - DC mode support is modeled as per-clock soft maxima discovered from PMFW.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr.h`
- Purpose: internal sequencing header for DCN4.01 clock updates.
- Important symbols/configuration:
  - `DCN401_CLK_MGR_MAX_SEQUENCE_SIZE 30`.
  - `union dcn401_clk_mgr_block_sequence_params` packs all per-step payload variants.
  - `enum dcn401_clk_mgr_block_sequence_func` names every executable step, from SMU hardmins to DTO updates and PSR wait-loop programming.
  - `struct dcn401_clk_mgr` extends `clk_mgr_internal` with a preallocated `block_sequence[]`.
- Dependencies: `clk_mgr_internal` plus forward use of `dc_state` and `dmcu`.
- Integration role: defines the mini “instruction set” consumed by `dcn401_execute_block_sequence()`.
- Risks: correctness depends on matching the enum tag with the corresponding union member; there is no type-safe enforcement.
- Study notes: the design decouples policy derivation from side effects, which is why the `.c` file can build one sequence, execute it, then build a second.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.c`
- Purpose: DCN4.01 DALSMC mailbox transport and SMU wrapper layer.
- Important symbols/configuration:
  - Mailbox registers are raw MMIO numbers: `mmDAL_MSG_REG`, `mmDAL_ARG_REG`, `mmDAL_RESP_REG`.
  - Core helpers: `dcn401_smu_wait_for_response()`, `dcn401_smu_send_msg_with_param()`, plus delay-accounting variants used for hardmin-status timing.
  - Version checks: `dcn401_smu_get_smu_version()`, `dcn401_smu_check_driver_if_version()`, `dcn401_smu_check_msg_header_version()`.
  - Hardmin plumbing: `dcn401_smu_set_hard_min_by_freq()`, `dcn401_smu_get_hard_min_status()`, `dcn401_smu_wait_hard_min_status()`.
  - DPM discovery: `dcn401_smu_get_dpm_freq_by_index()`, `dcn401_smu_get_dc_mode_max_dpm_freq()`, `dcn401_smu_get_num_of_umc_channels()`.
- Dependencies: `dalsmc.h`, `dcn401_smu14_driver_if.h`, `clk_mgr_internal.h`, `reg_helper.h`, logger/trace macros.
- Integration role: the only layer that knows the DCN401 SMU mailbox register layout and DALSMC encoding; the main clock manager calls these wrappers exclusively.
- Risks:
  - Most functions do not check `smu_present`; they assume the caller already gated access.
  - The transport does not fail fast if the initial “response register ready” wait times out.
  - There is visible unit ambiguity around hardmin responses: comments mention MHz while logs/callers treat returned values as KHz.
  - Temporary `#ifndef` fallbacks for `DALSMC_MSG_SubvpUclkFclk` and `DALSMC_MSG_GetNumUmcChannels` indicate header drift risk.
- Study notes: this protocol uses `0` as the “waiting” response value, unlike DCN35/DCN42 which use explicit busy codes.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_clk_mgr_smu_msg.h`
- Purpose: prototype header for the DCN4.01 SMU message layer.
- Important symbols: declarations for version checks, hardmin setters, P-state toggles, CAB, WM transfer, display count, DPM queries, and UMC-channel discovery.
- Dependencies: `os_types.h`, `core_types.h`, forward declaration of `struct clk_mgr_internal`.
- Integration role: narrow API boundary between the policy-heavy clock manager and the transport-heavy SMU mailbox implementation.
- Risks: units and side effects are only documented informally by names/comments in the `.c` file; the header itself does not encode them.
- Study notes: all interfaces are phrased in terms of `clk_mgr_internal`, reinforcing that this is not a generic SMU library.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn401/dcn401_smu14_driver_if.h`
- Purpose: stripped-down SMU14 driver-interface ABI header with only the DAL-relevant definitions.
- Important symbols/configuration:
  - `SMU14_DRIVER_IF_VERSION 0x1`.
  - `PPCLK_e` ordering for clock IDs used in DALSMC messages.
  - `WatermarkRowGeneric_t`, `Watermarks_t`, `WatermarksExternal_t`.
  - `TABLE_WATERMARKS 2` and the rest of the table namespace.
- Dependencies: none in this file.
- Integration role: supplies the binary table layout and clock-ID enum used by the DCN401 SMU transport and watermark upload path.
- Risks:
  - It is explicitly “stripped-down”, so sync with the real firmware header is manual.
  - Table IDs differ from the DCN35/DCN42 local PMFW headers, so cross-generation reuse would be wrong.
- Study notes: this file is the DCN401-specific ABI anchor; the clock manager and SMU transport treat it as authoritative for table packing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.c`
- Purpose: DCN4.2 clock-manager implementation for both ASIC and FPGA-like flows, including SMU control, CLIP-based clock readback, watermark programming, and DMCUB notification.
- Important symbols/configuration:
  - `dcn42_has_active_display()` decides whether the system can enter/display low power by counting active streams and enabled DIGs.
  - `dcn42_get_clock_freq_from_clkip()` derives current clock frequencies from `CLK8_CLK*_CURRENT_CNT` and `TIMER_THRESHOLD`.
  - `dcn42_update_clocks()` manages z-state policy, DTBCLK enable/disable, hard-min DCFCLK, deep-sleep DCFCLK, DISPCLK/DPPCLK ordering, and DMUB `NOTIFY_CLOCKS`.
  - `dcn42_get_smu_clocks()` DMA-pulls `DpmClocks_t_dcn42` and populates `bw_params`, including reversed memory-Pstate ordering and fixed `dtbclk`.
  - `dcn42_build_watermark_ranges()` and `dcn42_notify_wm_ranges()` build/upload watermark rows.
  - `dcn42_update_clocks_fpga()` is a separate path that bypasses PMFW and programs a fixed simulation-oriented clock model.
- Dependencies: `dcn42_smu.h`, `clk_mgr_internal.h`, `dce100`/`dcn20`/`dcn30`/`dcn31`/`dcn35` helpers, DM helpers, DMUB service, BIOS integrated info, link service, register headers for CLKIP and DCN blocks.
- Integration role: top-level policy layer for DCN4.2; it translates DML bandwidth results into SMU commands, DTO updates, low-power policy, and debug snapshots.
- Risks:
  - `dcn42_notify_wm_ranges()` returns early when `wm_table.entries[WM_A].valid == true`; given the later code sets those entries valid before upload, this looks fragile for repeat notifications.
  - `dcn42_bw_params` is a file-global static object reused across instances.
  - `dcn42_get_smu_clocks()` is invoked more than once during construction when SMU is present.
  - DTB DTO update is a no-op here, so DTB state changes rely entirely on PMFW/hardware behavior.
  - The file still carries porting TODOs and reuse from older generations, so some behavior is transitional.
- Study notes:
  - This generation measures clocks from CLKIP counters instead of dentist-only derivation.
  - The low-power path sends `display_idle_optimization` flags rather than directly forcing every clock.
  - FPGA mode deliberately ties `fclk` and `dppclk` together because both ride the same SCEMI clock.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_clk_mgr.h`
- Purpose: public internal header for the DCN4.2 clock manager.
- Important symbols/configuration:
  - `NUM_CLOCK_SOURCES 5`, `DCN42_CLKIP_REFCLK 48000`.
  - `struct dcn42_smu_watermark_set`, `struct dcn42_ss_info_table`, `struct clk_mgr_dcn42`.
  - Prototypes for normal/FPGA init-update flows, watermark helpers, SMU table pulls, DPP/DTB DTO helpers, SS helpers, and max-clock queries.
- Dependencies: `clk_mgr_internal.h`, plus forward use of DC core types and `struct dcn42_smu_dpm_clks`.
- Integration role: shared declaration surface for `dcn42_clk_mgr.c` and its sibling SMU code.
- Risks:
  - The header declares `dcn42_has_active_display()` twice.
  - `dcn42_get_active_display_cnt_wa()` is declared here but no implementation is visible in this prompt.
  - Many helpers are exposed that are really implementation details of the `.c` file.
- Study notes: compared with DCN401, this header exports more helper-level functions directly, reflecting a less encapsulated implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.c`
- Purpose: DCN4.2 PMFW mailbox transport and clock-control wrapper layer.
- Important symbols/configuration:
  - Mailbox register aliases: `DAL_MSG_REG`, `DAL_RESP_REG`, `DAL_ARG_REG` mapped onto `MP1_SMN_C2PMSG_71/72/73`.
  - `DALSMC_MSG_*` IDs cover PMFW version, `dispclk`, `dppclk`, hard-min DCFCLK, deep-sleep DCFCLK, PME restore, DPM/WM table transfer, idle optimization, `dprefclk`, `dtbclk`, Z-state control, DTB enable, IPS2 exit/query.
  - `dcn42_smu_wait_for_response()` treats `DALSMC_Result_CmdRejectedBusy` as the busy sentinel.
  - `dcn42_smu_send_msg_with_param()` is the central transaction helper and returns the post-command `DAL_ARG_REG` contents.
- Dependencies: `core_types.h`, `clk_mgr_internal.h`, `reg_helper.h`, `dm_helpers.h`, `dcn42_smu.h`, MP15 register headers, logger types.
- Integration role: firmware-facing backend for `dcn42_clk_mgr.c`; all SMU clock programming and table transfer flows pass through this file.
- Risks:
  - The response protocol differs from DCN401: this code clears the response register by writing the busy code, so mixing helpers across generations would break.
  - Several message IDs are defined but not wrapped or used in the visible clock-manager code.
  - `union dcn42_dpia_host_router_bw` is unused here.
  - The header declares a TMDP-refclk helper that is not implemented in this visible file.
- Study notes: this file is structurally closer to `dcn35_smu.c` than to the DALSMC transport used by DCN401.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn42/dcn42_smu.h`
- Purpose: local PMFW ABI header for DCN4.2, including DMA table formats and SMU wrapper declarations.
- Important symbols/configuration:
  - `PMFW_DRIVER_IF_VERSION 7`.
  - Watermark ABI: `WatermarkRowGeneric_t`, `Watermarks_t`, `WM_CLOCK_e`, `NUM_WM_RANGES`.
  - DPM ABI: `DpmClocks_t_dcn42` with display, SoC, VCN, FCLK, voltage, and memory-Pstate arrays.
  - Table IDs: `TABLE_WATERMARKS 1`, `TABLE_DPMCLOCKS 4`.
  - `display_idle_optimization_u` bit-pack used for low-power display-off requests.
- Dependencies: `os_types.h`; callers also rely on `large_integer` and `enum dcn_zstate_support_state` coming from other headers.
- Integration role: binary-contract header for the GART DMA tables used by `dcn42_get_smu_clocks()` and watermark uploads, plus prototypes for the SMU wrapper functions.
- Risks:
  - `#ifndef PMFW_DRIVER_IF_H` again makes include order part of correctness.
  - The header declares `dcn42_vbios_smu_enable_48mhz_tmdp_refclk_pwrdwn()` but the visible implementation file does not define it.
  - As with the other PMFW headers, any field-order drift is an ABI bug.
- Study notes: this header stays close to the DCN35-style PMFW interface, but with a newer interface version and no DCN351-style alternate DPM struct.
