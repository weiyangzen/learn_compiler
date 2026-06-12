# Chunk Research: chunk_bda051c29425_0053

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 128565-131296

## Scope

This chunk is a generated AMD DCN/DPCS register field header section. It does not define executable C code; it defines preprocessor constants for bit shift positions in DPCS 4.2.3 PHY control/status registers. The macro naming pattern is `REGISTER__FIELD__SHIFT`, where the value is the bit index used by register helper code to compose, extract, or update MMIO/indirect-register fields.

The range starts in the middle of `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_IN_0`, carrying only its trailing `RESERVED_15_6` shift. It then covers the rest of the `RAWLANE3` RX/FSM shift definitions and proceeds through repeated always-on lane groups `RAWLANEAON0`, `RAWLANEAON1`, and the beginning of `RAWLANEAON2`. The range ends inside `C20_PHY_CR1_RAWLANEAON2_DIG_RX_ADPT_ATT_BANK_0`.

## APIs

The visible API surface is a large set of `#define` constants consumed by AMD display register access macros and resource tables. Major register groups in this chunk are:

- `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_*`: firmware/RX cross-interface override, acknowledge, figure-of-merit, TX pre/main/post direction, clock enable/reset, and output acknowledge fields.
- `C20_PHY_CR1_RAWLANE3_DIG_RX_IRQ_CTL_*`: RX interrupt mask, enable, status, and clear shifts for request, rate, pstate, adapt request/disable, reset, termination control, and margining events.
- `C20_PHY_CR1_RAWLANE3_DIG_RX_CTL_*`: RX termination code, adaptation mode/selection/status, PPM drift, CDR detector status, PMA miscellaneous control, margining deltas/status/error, FSM interrupt enables, IQ phase adjustment, and PMA handshaking fields.
- `C20_PHY_CR1_RAWLANE3_DIG_FSM_*`: PHY firmware state-machine override/jump controls, breakpoints, memory/status monitors, firmware scratch/debug registers, fast-mode flags, calibration-skip knobs, and RX calibration status.
- `C20_PHY_CR1_RAWLANEAON0_DIG_TX_*` and `C20_PHY_CR1_RAWLANEAON1_DIG_TX_*`: always-on lane TX firmware state, SRAM recording controls, startup/continuous algorithm controls, fast flags, HP protection and transceiver-mode overrides, TX disable, DCC range/code banks for MPLLA/MPLLB, calibration done banks, and recalibration bank selectors.
- `C20_PHY_CR1_RAWLANEAON0_DIG_RX_*`, `RAWLANEAON1_DIG_RX_*`, and the beginning of `RAWLANEAON2_DIG_RX_*`: RX startup/continuous calibration skip controls, startup adaptation skip controls, fast flags, VGEN/sigdet/AFE/reference/DFE offsets, AFE CTLE/VGA/buffer offsets, RX DCC/IQ calibration banks, calibration done/status selectors, IQ control, and initial adaptation result fields.

Fields are mostly 16-bit register slices. Common field starts are `0x0`, `0x1`, `0x2`, `0x4`, `0x5`, `0x7`, `0x8`, `0x9`, `0xa`, `0xd`, `0xe`, and `0xf`, matching low/high halves, packed bit flags, or reserved upper ranges. This chunk contains shift definitions only; corresponding masks and register offsets are outside the visible range or in sibling generated headers.

## Control Flow

There is no local runtime control flow. The effective control flow is produced at compile time by C preprocessor substitution in code that includes this header. Driver code selects a register, combines an offset from `dpcs_4_2_3_offset.h` with a shift/mask pair from this header, and then uses AMD display register helper macros to read, update, or poll the hardware field.

The order of definitions is still meaningful for maintainability and generation consistency: fields are grouped by register comment headers, then by lane block (`RAWLANE3`, `RAWLANEAON0`, `RAWLANEAON1`, `RAWLANEAON2`). The repeated `RAWLANEAON*` sections mirror each other so lane-specific code can use predictable macro names.

## State

The state represented here is hardware state, not C storage:

- RX firmware handshake and override state, including acknowledge, valid, request/reset, clock enable, and adaptation figure-of-merit fields.
- RX interrupt state and control state, including mask/enable/status/clear bits for link rate, pstate, adaptation, reset, termination, and margining flows.
- RX calibration/adaptation state, including termination code, adaptation mode, IQ/phase adjustment, PPM drift, CDR state, DFE/AFE/VGA/CTLE offsets, DCC code banks, IQ calibration banks, and adaptation done/result values.
- PHY firmware state-machine state, including override/jump controls, breakpoints, scratch/debug registers, fast-path flags, and skip bits for startup, rate, and continuous calibration steps.
- TX calibration state for always-on lane blocks, including MPLLA/MPLLB DCC banks, full/half-rate calibration done flags, TX DCC code fields, and TX disable/override controls.

Reserved field macros are part of the generated contract. They indicate unused or reserved bit ranges and also document where consumers must avoid writing arbitrary values unless a hardware sequence explicitly requires it.

## Dependencies

Visible and inferred dependencies include:

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c`, which includes `dpcs/dpcs_4_2_3_offset.h` and this `dpcs_4_2_3_sh_mask.h` header for DCN 3.1.6 resource/register definitions.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which provides the register addresses matching these shift macros.
- AMD display register helper macros and structures that conventionally pair `*_SHIFT` and `*_MASK` constants for field encode/decode operations.
- Hardware register specifications for the DPCS 4.2.3 C20 PHY CR1 lane blocks. The chunk is generated from those specs and should stay synchronized with the offset header and any corresponding mask definitions.
- Similar generated headers, such as `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`, which contain matching or closely related `C20_PHY_CR1_RAWLANEAON*` field names and can provide cross-generation comparison points.

## Risks

- A wrong shift value silently corrupts hardware programming. For packed fields such as DCC CM/DIFF code halves, calibration done flags, or startup skip bits, a one-bit error can update the wrong control bit while appearing syntactically valid.
- These macros are generated and highly repetitive. Manual edits can desynchronize `*_SHIFT` values from the matching `*_MASK` values or from offsets in `dpcs_4_2_3_offset.h`.
- The chunk includes many `RESERVED_*` fields. Treating reserved ranges as writable control fields can violate hardware programming requirements and cause unpredictable PHY behavior.
- The chunk crosses repeated lane instances. Copy/paste changes between `RAWLANEAON0`, `RAWLANEAON1`, and `RAWLANEAON2` can accidentally mix lane prefixes, causing code for one lane to address fields in another lane's register namespace.
- The visible range starts and ends mid-register-family. Any analysis or regeneration that treats this chunk as self-contained may miss the preceding field for `RAWLANE3_DIG_RX_FW_XF_IN_0` and following adaptation-bank fields for `RAWLANEAON2`.
- Because the file is a header consumed through broad AMD display include paths, macro-name changes are API breaks even though no function signature changes.

## Unresolved Cross-Chunk References

- The beginning of `C20_PHY_CR1_RAWLANE3_DIG_RX_FW_XF_IN_0` is before line 128565; only `RESERVED_15_6__SHIFT` is visible here.
- The `RAWLANEAON2` RX adaptation result block continues after line 131296 with VGA, CTLE, DFE tap, IQ, reference-error, and adaptation-done fields.
- Corresponding `*_MASK` constants for this line range are not visible in this chunk. They must be checked elsewhere in this header or generated sibling headers before editing or using the shifts directly.
- Register offset definitions for every visible `C20_PHY_CR1_*` register are outside this file in `dpcs_4_2_3_offset.h`.
- The actual call sites that read, write, or poll these fields are outside the chunk. This report identifies the hardware-field API but does not prove which fields are actively used by DCN 3.1.6 code.
