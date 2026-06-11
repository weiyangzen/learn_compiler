## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_clk_mgr.c`
- Purpose: DCN3.14 clock-manager implementation for display clocks, power-state transitions, watermark upload, and SMU/DMCUB coordination.
- Important symbols: `dcn314_update_clocks`, `dcn314_init_clocks`, `dcn314_clk_mgr_construct`, `dcn314_clk_mgr_helper_populate_bw_params`, `dcn314_build_watermark_ranges`, `dcn314_get_active_display_cnt_wa`, `dcn314_disable_otg_wa`. Static data includes `dcn314_bw_params`, DDR5/LPDDR5 watermark tables, SSC LUT, dummy SMU tables, and hardcoded register base maps.
- Dependencies: internal clock manager helpers (`should_set_clock`, `TO_CLK_MGR_INTERNAL`), older generation helpers (`dce12_get_dp_ref_freq_khz`, `dcn20_update_clocks_update_dpp_dto`, `dcn31_get_dtb_ref_freq_khz`, `dce_adjust_dp_ref_freq_for_ss`), SMU API in `dcn314_smu.*`, DMUB command transport, BIOS `integrated_info`, GPU memory alloc/free helpers, link encoder and timing generator callbacks.
- Integration role: translates bandwidth results in `context->bw_ctx.bw.dcn.clk` into SMU hard-min clock requests, toggles `dtbclk` and Z-state policy, updates DPP DTO ordering around DPPCLK changes, and uploads watermark/DPM-derived clock tables for PMFW use.
- Risks: mutates `new_clocks->dppclk_khz` in place to enforce a 100 MHz floor; relies on several workarounds for TMDS/OTG and assumes DIG/PHY coupling; `dcn314_dump_clk_registers` is a stub; DPM-table parsing assumes at least one valid FCLK and matching PMFW table sizes; register constants are locally hardcoded.
- Study notes: compare this file with `dcn315`/`dcn316` to see the family pattern; the most platform-specific logic is DPM-table-to-`clk_bw_params` translation and the low-power/Z-state sequencing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_clk_mgr.h`
- Purpose: public interface and private wrapper types for the DCN3.14 clock manager.
- Important symbols: `struct clk_mgr_dcn314`, `struct dcn314_smu_watermark_set`, `struct dcn314_ss_info_table`, plus prototypes for construct/destroy/init/update/equality/SSC-query helpers.
- Dependencies: embeds `struct clk_mgr_internal`; forward-declares `struct dcn314_watermarks`; uses `union large_integer` from shared headers.
- Integration role: gives the rest of DC a concrete clock-manager type with extra SMU watermark backing storage.
- Risks: minimal logic here, but the header exposes only a narrow API; many operational details are hidden in the `.c` and SMU headers.
- Study notes: useful as the map of what DCN3.14 adds beyond generic `clk_mgr_internal`: mainly watermark backing storage and SSC metadata.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.c`
- Purpose: SMU message transport layer for DCN3.14 PMFW-controlled clocks and tables.
- Important symbols: `dcn314_smu_send_msg_with_param`, `dcn314_smu_wait_for_response`, setters for dispclk/dppclk/dcfclk/deep-sleep dcfclk/dtbclk, watermark/DPM DRAM address programming, Z-state support, PME WA, and idle optimization.
- Dependencies: MP 13.0.5 register offsets, `REG_READ/WRITE`, kernel delay helpers, `dm_helpers_smu_timeout`, shared clock-manager debug flags, table IDs from `dcn314_smu.h`.
- Integration role: abstracts PMFW mailbox protocol so `dcn314_clk_mgr.c` can request clocks and transfer tables without open-coding register transactions.
- Risks: busy/timeout behavior is critical; failures are mostly surfaced as `-1`/asserts. `dcn314_smu_set_zstate_support` always sends `VBIOSSMC_MSG_AllowZstatesEntry` with different params, even for disallow, so semantics depend entirely on firmware behavior. Some message IDs are marked “TODO” or “not used”.
- Study notes: this file is mostly policy-free transport. The interesting behavior is error handling for failed hard-min DCFCLK and watermark table transfer.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn314/dcn314_smu.h`
- Purpose: SMU-facing ABI definitions for DCN3.14 clock/DPM/watermark data.
- Important symbols: `DpmClocks314_t`, `DfPstateTable314_t`, `WCK_RATIO_e`, `struct dcn314_watermarks`, `struct dcn314_smu_dpm_clks`, `union display_idle_optimization_u`, and all SMU function prototypes.
- Dependencies: includes `smu13_driver_if_v13_0_4.h` for shared PMFW types/constants.
- Integration role: defines the in-memory layout transferred between driver and SMU, especially DPM tables and watermark rows.
- Risks: ABI-sensitive layout; field sizes/order must match firmware exactly. `WckRatio` interpretation directly affects memory-speed derivation in the clock manager.
- Study notes: read alongside `dcn314_clk_mgr_helper_populate_bw_params`; that function consumes this table almost field-for-field.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.c`
- Purpose: DCN3.15 clock-manager implementation, structurally similar to 3.14 but with a different SMU protocol and simpler state model.
- Important symbols: `dcn315_update_clocks`, `dcn315_clk_mgr_construct`, `dcn315_clk_mgr_helper_populate_bw_params`, `UNSUPPORTED_DCFCLK`, `MIN_DPP_DISP_CLK`, watermark-table builders/notifiers, OTG workaround helpers.
- Dependencies: `dcn315_smu.*`, `dcn31` init/equality/DTB helpers, `dcn20_update_clocks_update_dpp_dto`, BIOS `integrated_info`, DMUB notification path, link encoder/tg callbacks.
- Integration role: applies requested display clocks, optionally locks p-state changes by pushing an impossible `dcfclk`, uploads watermarks, and builds bounding-box tables from PMFW DPM data.
- Risks: `new_clocks->dcfclk_khz` is overwritten with `UNSUPPORTED_DCFCLK` when p-state switching is disabled; OTG disable logic depends on current-state link encoder activity; hardcoded default clock table is partially sparse and then backfilled.
- Study notes: this is a bridge generation. Compared with 3.14, it drops explicit Z-state SMU messaging and relies more on inherited `dcn31` helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_clk_mgr.h`
- Purpose: type declarations and lifecycle entry points for the DCN3.15 clock manager.
- Important symbols: `struct clk_mgr_dcn315`, `struct dcn315_smu_watermark_set`, `dcn315_clk_mgr_construct`, `dcn315_clk_mgr_destroy`.
- Dependencies: `clk_mgr_internal.h`, forward declaration of `struct dcn315_watermarks`.
- Integration role: wraps the generic manager with SMU watermark storage.
- Risks: no logic, but this header shows that 3.15 keeps fewer exported helpers than 3.14.
- Study notes: useful for comparing family-specific wrapper shape across 314/315/316.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.c`
- Purpose: PMFW mailbox implementation for DCN3.15, including indexed-register write retry for message ID delivery.
- Important symbols: `dcn315_smu_send_msg_with_param`, `dcn315_smu_wait_for_response`, `SMU_REGISTER_WRITE_RETRY_COUNT`, getters for DPREF/DTB clocks, setters for disp/dpp/dcf/dtb/idle optimization, table transfer helpers.
- Dependencies: MP 13.0.5 offsets, indexed register access macros `IX_REG_SET_SYNC`/`IX_REG_GET_SYNC`, shared debug flags, helper timeout reporting.
- Integration role: concrete transport for all SMU operations used by `dcn315_clk_mgr.c`.
- Risks: message-ID writes can fail and are retried only five times; unlike 3.14, there is less explicit handling of non-OK firmware results beyond timeout/assert paths. `dcn315_smu_get_dtbclk` exists but is unused in the visible clock-manager code.
- Study notes: the register programming sequence differs materially from 3.14/3.16; that is the main platform-specific detail here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn315/dcn315_smu.h`
- Purpose: defines the DCN3.15 SMU ABI for DPM clocks, watermark rows, and idle optimization bits.
- Important symbols: `DpmClocks_315_t`, `DfPstateTable_t`, `WatermarkRowGeneric_t`, `WM_CLOCK_e`, `TABLE_WATERMARKS`, `TABLE_DPMCLOCKS`, `union display_idle_optimization_u`.
- Dependencies: `os_types.h` for base types and `union large_integer`.
- Integration role: describes the exact table layouts exchanged with PMFW and consumed by `dcn315_clk_mgr_helper_populate_bw_params`.
- Risks: ABI-sensitive fixed-size arrays and enums. Prototype `dcn315_smu_request_voltage_via_phyclk` is declared here but not implemented in the visible `.c`, so consumers must not rely on it from this subset.
- Study notes: compared with 3.14/3.16, this header is self-contained rather than importing a generated SMU interface header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_clk_mgr.c`
- Purpose: DCN3.16 clock-manager implementation, again following the same AMD display clock-manager template with 3.16-specific DPM-table interpretation.
- Important symbols: `dcn316_update_clocks`, `dcn316_clk_mgr_construct`, `dcn316_clk_mgr_helper_populate_bw_params`, `find_clk_for_voltage`, watermark helpers, OTG WA, PME WA.
- Dependencies: `dcn316_smu.*`, `dcn31` init/equality/DTB helpers, `dcn20_update_clocks_update_dpp_dto`, BIOS integrated info, DMUB notification, register helper macros.
- Integration role: consumes requested clocks, drives PMFW hard-min clock settings, builds watermarks, and maps SMU DPM voltage/clock arrays into bandwidth tables.
- Risks: `dentist_vco_freq_khz` is hardcoded to `2500000` due bring-up issues, with a fallback comment mismatch (`2400MHz`); DPM parsing assumes valid voltage-to-clock relationships; DTB ref-clock adjustment for SSC is commented out in construct.
- Study notes: the key difference vs 3.14/3.15 is `find_clk_for_voltage`, which builds the clock table by matching SOC voltage levels rather than walking DCFCLK/FCLK more directly.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_clk_mgr.h`
- Purpose: wrapper declarations for the DCN3.16 clock manager.
- Important symbols: `struct clk_mgr_dcn316`, `struct dcn316_smu_watermark_set`, construct/destroy prototypes.
- Dependencies: `clk_mgr_internal.h`.
- Integration role: adds SMU watermark backing storage to the generic manager.
- Risks: none in header logic.
- Study notes: nearly identical to the 3.15 wrapper header.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.c`
- Purpose: DCN3.16 PMFW mailbox transport and clock/table control.
- Important symbols: `dcn316_smu_send_msg_with_param`, `dcn316_smu_wait_for_response`, setters for disp/dpp/dcf/dtb/idle optimization, table transfers, `dcn316_smu_get_dpref_clk`, `dcn316_smu_get_smu_fclk`.
- Dependencies: MP 13.0.8 offsets and masks, shared helper macros, timeout reporting, delay helpers.
- Integration role: low-level PMFW interface used by `dcn316_clk_mgr.c`.
- Risks: unlike 3.14, failed non-timeout responses are not specially classified; response value handling is mostly “wait, send, assert on busy timeout”. Some defined messages like `SetPhyclkVoltageByFreq` are not wrapped by visible helpers.
- Study notes: compare directly with 3.14 SMU transport; the message map is similar but PMFW register block changed.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn316/dcn316_smu.h`
- Purpose: DCN3.16 SMU ABI definitions for DPM clocks, watermark rows, WCK ratio, and idle optimization.
- Important symbols: `DpmClocks_316_t`, `DfPstateTable_t` with `WckRatio`, `WCK_RATIO_e`, `struct dcn316_watermarks`, table IDs, SMU function prototypes.
- Dependencies: `os_types.h`.
- Integration role: shared layout contract between PMFW mailbox transfers and clock-table population logic.
- Risks: array sizes are larger than 3.15 (`8` clock levels for many domains), so cross-generation reuse must respect structure differences.
- Study notes: this header explains why `dcn316_clk_mgr_helper_populate_bw_params` can compute max dispclk/dppclk globally but map DCFCLK/SOCCLK by voltage.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dalsmc.h`
- Purpose: shared DAL-to-SMU message ID and result-code definitions for DCN3.2.x.
- Important symbols: `DALSMC_MSG_*` values, `DALSMC_Result_*`, `CHECK_HARD_MIN_CLK_*` bitmasks, `FclkSwitchAllow_e`.
- Dependencies: none beyond basic C preprocessor usage.
- Integration role: forms the message ABI consumed by `dcn32_clk_mgr_smu_msg.c`.
- Risks: these constants are firmware ABI; mismatches would break every SMU mailbox request silently or catastrophically.
- Study notes: `DALSMC_MSG_ReturnHardMinStatus` and the hard-min bitmasks are especially important for the DCN3.2 hard-min polling logic.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.c`
- Purpose: full-featured DCN3.2 clock manager with dynamic SMU DPM discovery, dentist programming, UCLK/FCLK policy, watermark upload, and extensive debug/logging support.
- Important symbols: `dcn32_init_clocks`, `dcn32_update_clocks`, `dcn32_update_clocks_update_dpp_dto`, `dcn32_update_clocks_update_dentist`, `dcn32_get_memclk_states_from_smu`, `dcn32_dump_clk_registers`, `dcn32_build_wm_range_table`, `dcn32_auto_dpm_test_log`. Static register tables vary for DCN3.20 vs 3.21.
- Dependencies: `dcn32_clk_mgr_smu_msg.*`, `dcn30` SMU helpers, `dcn31` DTB helpers, DML FPU watermark builder, DC resource-pool bounding-box update hook, DCCG/DMCU/stream encoder callbacks, ASIC revision helpers.
- Integration role: central policy layer for SMU-managed display, fabric, memory, and timing clocks. It discovers available DPM levels, clamps to HW/display-debug limits, drives hard min/max requests, updates DTOs and dentist dividers, and keeps DMCU/PMFW synchronized.
- Risks: very stateful ordering. Clock rounding to dentist divisors intentionally mutates requested clocks; transitions to/from divider `127` use FIFO pixel drop/add workarounds; many behaviors are gated by debug knobs and ASIC revision; update logic mixes PMFW hard mins with direct register programming when override mode is enabled.
- Study notes: this is the richest file in the set. Follow the lifecycle: `construct` allocates state, `init_clocks` queries DPM topology, `update_clocks` applies mode-specific requests, `get_memclk_states_from_smu` refreshes bounding boxes after SMU discovery.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr.h`
- Purpose: exported DCN3.2 clock-manager API surface.
- Important symbols: `dcn32_init_clocks`, `dcn32_clk_mgr_construct`, `dcn32_update_clocks_update_dpp_dto`, `dcn32_clk_mgr_destroy`.
- Dependencies: shared `struct clk_mgr_internal`/`struct dc_state` types from included headers upstream.
- Integration role: declares the entry points used by DC resource creation and cross-file helpers.
- Risks: none in header logic.
- Study notes: this header is intentionally thin; almost all DCN3.2 detail stays private to the `.c` and SMU-message files.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.c`
- Purpose: DALSMC mailbox implementation for DCN3.2.x, including optional hard-min completion polling and MCLK/DMCUB coordination.
- Important symbols: `dcn32_smu_send_msg_with_param`, `dcn32_smu_set_hard_min_by_freq`, `dcn32_smu_send_fclk_pstate_message`, `dcn32_smu_send_cab_for_uclk_message`, `dcn32_smu_wait_for_dmub_ack_mclk`, `dcn32_smu_get_hard_min_status`, `dcn32_smu_wait_get_hard_min_status`.
- Dependencies: `dalsmc.h` message constants, register helper macros for `DAL_MSG/ARG/RESP`, tracing macros, ASIC-revision checks, `dcn32_smu13_driver_if.h` table IDs.
- Integration role: encapsulates the DCN3.2-specific PMFW command channel used by the main clock manager.
- Risks: success is defined as response register becoming `DALSMC_Result_OK`; there is no richer error decoding. Hard-min polling is version-gated and can spin/sleep up to 2 seconds. Several message IDs are duplicated locally because headers lag firmware.
- Study notes: the “hard min status” flow is the unique mechanism here; it explains why DCN3.2 clock updates can block until PMFW confirms fulfillment.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_clk_mgr_smu_msg.h`
- Purpose: declarations and local constants for the DCN3.2 SMU-message helper layer.
- Important symbols: `FCLK_PSTATE_NOTSUPPORTED`, `FCLK_PSTATE_SUPPORTED`, prototypes for FCLK/UCLK/WM/PME/mclk-ack helpers, `dcn32_smu_set_hard_min_by_freq`.
- Dependencies: `core_types.h`, `dcn30/dcn30_clk_mgr_smu_msg.h`.
- Integration role: bridge header between `dcn32_clk_mgr.c` and `dcn32_clk_mgr_smu_msg.c`.
- Risks: contains local duplicates of message/result constants “until available in dalsmc”, so drift between headers is possible.
- Study notes: small but important because it documents which PMFW actions DCN3.2 adds beyond the reused DCN3.0 mailbox layer.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn32/dcn32_smu13_driver_if.h`
- Purpose: compact SMU13 driver-interface definitions used by the DCN3.2 clock manager for PPCLK IDs and watermark table layout.
- Important symbols: `PPCLK_e`, `WatermarkRowGeneric_t`, `WatermarksExternal_t`, `TABLE_*` IDs, `SMU13_DRIVER_IF_VERSION`.
- Dependencies: none visible.
- Integration role: provides the ABI for DPM clock queries and watermark table transfer in DCN3.2.
- Risks: ABI-sensitive enum ordering, especially `PPCLK_*` values used in SMU hard-min/max messages.
- Study notes: `PPCLK_DTBCLK` and `PPCLK_UCLK/FCLK` are the key IDs referenced throughout `dcn32_clk_mgr.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn351_clk_mgr.c`
- Purpose: DCN3.5.1 wrapper that swaps in revised register offsets/masks, then delegates construction to the generic DCN3.5 manager.
- Important symbols: `clk_mgr_regs_dcn351`, `clk_mgr_shift_dcn351`, `clk_mgr_mask_dcn351`, `dcn351_clk_mgr_construct`.
- Dependencies: `dcn35_clk_mgr.h`, register-list macros `CLK_REG_LIST_DCN35` / `CLK_COMMON_MASK_SH_LIST_DCN32`.
- Integration role: isolates 3.5.1 register-map differences while reusing almost all DCN3.5 behavior.
- Risks: correctness depends on the new register map matching the shared DCN3.5 logic assumptions; this file does not add any behavioral fixes, only remaps registers.
- Study notes: good example of AMD’s pattern for minor-IP revisions: override tables, then call shared constructor.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/clk_mgr/dcn35/dcn35_clk_mgr.c`
- Purpose: DCN3.5/3.5.1 clock manager with SMU-controlled display clocks, DTB handling, low-power/IPS hooks, host-router bandwidth notification, and DPM-table translation for newer memory-state formats.
- Important symbols: `dcn35_update_clocks`, `dcn35_init_clocks`, `dcn35_clk_mgr_construct`, `dcn35_clk_mgr_helper_populate_bw_params`, `dcn35_disable_otg_wa`, `dcn35_notify_host_router_bw`, `dcn35_save_clk_registers`, `dcn35_is_spll_ssc_enabled`, `translate_to_DpmClocks_t_dcn35`, FPGA variants, low-power/IPS helpers.
- Dependencies: `dcn35_smu.*`, `dcn31` DTB ref helper, `dcn20` DTO update patterns, DMUB command transport, link service for USB4 DPIA/128b132b checks, BIOS integrated info, GPU memory allocation, DCCG callbacks.
- Integration role: extends earlier family logic with DTB enable/disable validation, IPS support checks, host-router bandwidth reporting to PMFW, and dual DPM-table support for DCN3.5 vs 3.5.1.
- Risks: many hardware-specific workarounds and conditional paths. `destroy` frees watermark memory with `DC_MEM_ALLOC_TYPE_FRAME_BUFFER` while `construct` allocates GART memory for the same object, which looks inconsistent in the visible code. Several register definitions differ between 3.5 and 3.5.1, making the wrapper/translation path easy to break.
- Study notes: this file is the most feature-expanded post-3.2 manager in the subset. Focus on three areas: OTG disable rules for HPO/stream changes, DPM-table translation from mem-pstate format, and PMFW notifications for DTB and host-router bandwidth.
