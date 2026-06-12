# Chunk Research: chunk_ecd8a3c8d82b_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_sh_mask.h`
Line range: 1-2401

## Scope

This chunk is the opening slice of a generated AMD DCN 3.1.5 shift/mask header. It contains the MIT-style AMD copyright/license header, the `_dcn_3_1_5_SH_MASK_HEADER` include guard, and generated C preprocessor constants for hardware register fields. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The visible API is the macro namespace used by AMD display register helpers: `<REGISTER>__<FIELD>__SHIFT` gives a field bit position and `<REGISTER>__<FIELD>_MASK` gives the already-positioned field mask. Within lines 1-2401 there are 2,165 `#define` lines: 1 include-guard define, 1,085 `__SHIFT` constants, and 1,079 `_MASK` constants. The six-shift difference is caused by the requested boundary ending inside `DC_PERFMON2_PERFCOUNTER_STATE`, after `PERFCOUNTER_STATE_SEL2__SHIFT` and before the remaining shifts and masks.

## APIs And Data Defined

- DCCG/display clock fields under `dce_dc_dccg_dccg_dfs_dispdec` and `dce_dc_dccg_dccg_dispdec`: `DENTIST_DISPCLK_CNTL`, PHYPLL pixel-clock resync controls A-E, DP/DTB DTO enable/phase/modulo registers, clock-gating delay controls, DCCG gate-disable controls, DCCG perfmon controls, DCCG deep-sleep/GTC DTO registers, SYMCLK and HDMISTREAM clock controls, DCCG soft-reset, test-clock selection, and audio DTO source/phase/modulo fields.
- OTG pixel-rate programming fields for instances 0-3: `OTG*_PIXEL_RATE_CNTL`, `DP_DTO*_PHASE`, `DP_DTO*_MODULO`, and `OTG*_PHYPLL_PIXEL_RATE_CNTL`. These expose DTO enable/status, DP DTO disable, add/drop pixel, half-rate, pipe DTO source, FIFO error, error count, and DTBCLK DTO divider fields.
- DSC/DPP clock DTO fields: `DSCCLK*_DTO_PARAM`, `DSCCLK_DTO_CTRL`, `DPPCLK*_DTO_PARAM`, and `DPPCLK_DTO_CTRL`, including per-instance enable and double-buffer enable bits.
- VSync counter/latch fields: `DCCG_VSYNC_OTG0_LATCH_VALUE` through `DCCG_VSYNC_OTG5_LATCH_VALUE`, `DCCG_VSYNC_CNT_CTRL`, and `DCCG_VSYNC_CNT_INT_CTRL`. These define latch enable, trigger selection, interrupt status/clear, and mask bits for OTG0-OTG5.
- DC perfmon 0 and 1 complete register groups: `DC_PERFMON{0,1}_PERFCOUNTER_CNTL`, `CNTL2`, `STATE`, `PERFMON_CNTL`, `PERFMON_CNTL2`, current-value interrupt/status/ack fields, and high/low read fields.
- DMCU control, firmware, RAM access, interrupt, communication, and counter fields under `dce_dc_dmu_dmcu_dispdec`: `DMCU_CTRL`, `DMCU_STATUS`, firmware start/end/ISR/checksum registers, ERAM/IRAM access controls and data, software/internal interrupt trigger/status, static-screen interrupts, interrupt-to-host masks, interrupt-to-uC masks, XIRQ/IRQ select registers, DMCU scratch, ABM interrupt counters, microcontroller clock gating, master/slave communication data/command/control registers, perfmon interrupt masks/selectors, DPRX interrupt masks/selectors, and continuation registers.
- DMCUB/RBBMIF security and timeout fields: `DMCUB_RBBMIF_SEC_CNTL`, `RBBMIF_TIMEOUT`, `RBBMIF_STATUS`, `RBBMIF_STATUS_2`, `RBBMIF_INT_STATUS`, `RBBMIF_TIMEOUT_DIS`, `RBBMIF_TIMEOUT_DIS_2`, and `RBBMIF_STATUS_FLAG`.
- The chunk starts the `dce_dc_dmu_dmu_dcperfmon_dc_perfmon_dispdec` block with full `DC_PERFMON2_PERFCOUNTER_CNTL` and `CNTL2` definitions, then cuts into `DC_PERFMON2_PERFCOUNTER_STATE`.

## Control Flow

There is no local runtime control flow. The effective flow is generated-header expansion:

1. A DCN 3.1.5 consumer includes `dcn_3_1_5_offset.h` and this `dcn_3_1_5_sh_mask.h`.
2. Register table macros such as `SR`, `CLK_SF`, `DCCG_SF`, `DMCU_SF`, or related token-pasting helpers select the register offset from the offset header and the field shift/mask from this header.
3. Runtime driver code uses those composed definitions through `REG_READ`, `REG_WRITE`, `REG_UPDATE`, `REG_GET`, `REG_SET`, `REG_WAIT`, or similar AMD display accessors.
4. Hardware effects occur only at those call sites; this chunk only defines compile-time constants.

Visible cross-file uses confirm the pattern: `dmub/src/dmub_dcn315.c` and `dc/irq/dcn315/irq_service_dcn315.c` include both the DCN 3.1.5 offset header and this shift/mask header. Generic and neighboring DC code also names fields from this range, such as `DENTIST_DISPCLK_CNTL` in clock-manager/DCCG paths, `OTG0_PIXEL_RATE_CNTL` in clock-source and debug-state paths, `DMCU_CTRL` in DMCU helpers, and `RBBMIF_TIMEOUT_DIS` in hardware-sequencer timeout handling.

## State And Data Effects

- The header declares no storage and mutates no C state.
- The constants indirectly define the layout of MMIO hardware state for display clocks, DCCG DTOs, PHYPLL pixel resync, DPP/DSC/DTB/DP/audio DTOs, VSync counters, DC perfmon counters, DMCU firmware/RAM/interrupt/communication state, DMCUB RBBMIF security, and RBBMIF timeout handling.
- Consumer writes using these fields can enable or disable clock paths, select clock sources, program DTO ratios, trigger or mask DMCU/host interrupts, acknowledge latched events, configure firmware-visible communication registers, disable timeout clients, or control performance counters.
- Consumer reads using these fields can decode done/status toggles, enable status, FIFO/error counters, VSync latch state, performance counter state, DMCU internal interrupt status, timeout clients, invalid RBBMIF access state, and communication register bytes.
- Repeated instance naming is stateful even though the macros are static. `OTG0` through `OTG3`, `DP_DTO0` through `DP_DTO3`, `DPPCLK0` through `DPPCLK3`, `DC_PERFMON0` through the partial `DC_PERFMON2`, and many OTG/VBLANK/ABM/DCPG interrupt fields must be paired with the matching register offset instance.

## Dependencies

- Depends on the matching register-offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_5_offset.h`; this file supplies field positions but not MMIO addresses.
- Depends on AMD display register-access macro conventions that paste register and field tokens into `__SHIFT` and `_MASK` macro names.
- Depends on the generated ASIC register database for legal field widths, reset values, access types, write-one-clear behavior, and enumerated field meanings. This header does not encode those semantics beyond names and masks.
- Depends on standard C preprocessor integer constant semantics. Many masks use high bits or full-width `0xFFFFFFFFL`, so consumers need unsigned-width-safe composition and extraction.
- Integration points visible from repository search include `dmub_dcn315.c` for DMUB register tables, `irq_service_dcn315.c` for DCN 3.1.5 interrupt source wiring, generic DCE/DCCG/DMCU/HWSS helpers for shared register families, and debug structures that record fields such as DENTIST and OTG pixel-rate state.

## Risks And Invariants

- Manual edits are high risk. These macros are hardware ABI data; an incorrect shift or mask can compile cleanly while programming the wrong MMIO bits at runtime.
- Shift/mask pairing is an invariant for complete register fields. This chunk intentionally violates local parity only at its end because `DC_PERFMON2_PERFCOUNTER_STATE` continues after line 2401.
- Field names containing `STATUS`, `CLEAR`, `ACK`, `MASK`, `DISABLE`, `FORCE`, `ENABLE`, `RESET`, `TIMEOUT`, and `INT` are behaviorally sensitive. A correct bit position used in the wrong read/modify/write pattern can accidentally clear events, leave interrupts masked, disable clocks, or hide timeout clients.
- Several registers expose full 32-bit values, including DTO phase/modulo, latch values, perfmon low/current values, scratch registers, and RBBMIF status. Access helpers should not treat those as narrow fields or preserve stale bits around full-register writes.
- Repeated register blocks are easy to mis-pair. For example, `DMCU_INTERRUPT_TO_UC_EN_MASK`, `_CONTINUE`, `_2`, and matching XIRQ/IRQ selector variants have similar field names but different semantic windows and bit positions.
- The generated macro names include legacy or hardware-specific spellings such as `DCCG_AUDIO_DTO0_MODULE`/`DCCG_AUDIO_DTO1_MODULE`; consumers must use the generated names exactly rather than inferred spelling variants.
- `RBBMIF_TIMEOUT_DIS` covers clients 0-31 and `RBBMIF_TIMEOUT_DIS_2` covers clients 32-38. Code that assumes only one timeout-disable register can leave higher clients enabled.

## Unresolved Cross-Chunk References

- Lines after 2401 complete `DC_PERFMON2_PERFCOUNTER_STATE` and continue the rest of the DC perfmon/DMCU/DCN 3.1.5 register field map.
- The matching offsets for every register named here are outside this chunk in `dcn_3_1_5_offset.h`.
- Higher-level programming sequences for DCCG clock changes, DTO programming, DMUB/DMCU firmware interaction, interrupt handling, perfmon setup, and timeout management are in driver C files outside this generated header.
- Legal values for source-select, run-enable mode, perfcounter event, interrupt route, DMCU internal interrupt code, RBBMIF security/trust level, and similar multi-bit fields are not defined in this chunk.
- The file-level include guard closes near the end of the full 62,071-line header, far outside this first chunk.
