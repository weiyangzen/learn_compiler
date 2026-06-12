# Chunk Research: chunk_86ea20947ae9_0058

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: `139236-141672`

## Scope

This chunk is a generated DCN 3.2.0 ASIC register shift/mask header slice for C20 PHY CR2 raw lanes. It defines C preprocessor constants only; there are no functions, structs, enums, storage declarations, includes, or executable statements in this range.

The range starts at the complete `C20_PHY_CR2_RAWLANE1_DIG_TX_PCS_XF_OVRD_IN_1` group and continues through most of raw lane 1 plus the beginning of raw lane 2. It ends on the comment line for `C20_PHY_CR2_RAWLANE2_DIG_RX_FW_XF_TXMAIN_DIR`; the shift/mask definitions for that register are outside this chunk.

Each register field is represented by the generated pair pattern:

- `<REGISTER>__<FIELD>__SHIFT`: field least-significant bit position.
- `<REGISTER>__<FIELD>_MASK`: bit mask for extracting or composing the field.

## APIs And Data Defined

The exported interface is a large set of preprocessor constants consumed by AMDGPU display register helpers and PHY setup code. The constants are hardware ABI descriptors rather than runtime APIs.

Major visible register families:

- `C20_PHY_CR2_RAWLANE1_DIG_TX_PCS_XF_*`: TX PCS lane input/override/output handshake and context configuration. Fields cover `RESET`, `REQ`, `ACK`, `PSTATE`, low-power detect, data enable, polarity invert, clock ready, beacon enable, MPLL enable, master MPLL A/B state, receiver-detect request/result, deskew enable, recalibration force/skip, context select, rate, width, MPLLB select, VREG/VBOOST, IBOOST, KR driver enable, DCC, termination, and TX unique ID.
- `C20_PHY_CR2_RAWLANE1_DIG_TX_FW_XF_*`: TX firmware-facing transfer controls. Fields cover reset/request override, power state, low-power detect, rate, MPLLB selection, TX pre/main/post cursor values, RX-to-TX loopback enable, `ACK`, `LANE_NUMBER`, and TX firmware output state such as `VREADY`.
- `C20_PHY_CR2_RAWLANE1_DIG_TX_IRQ_CTL_*`: TX interrupt mask, enable-flag, status, and clear macros for rate, reset, request, RX-to-TX parallel loopback enable/disable, RTUNE, termination control, and lane transceiver mode events.
- `C20_PHY_CR2_RAWLANE1_DIG_TX_CTL_*`: TX controller state and control fields for FSM enable/reset/manual mode, FSM state/LPD state, clock control, off-cancellation continuous status, rate IRQ acknowledge, termination code, firmware power-up done, and MPLL A/B restart calibration control.
- `C20_PHY_CR2_RAWLANE1_DIG_TX_PMA_XF_*`: TX PMA transfer macros for lane/supervisor override inputs, PMA inputs/outputs, receiver-detect, RTUNE request/result/done/error, busy flags, RTUNE code, VREG status, and lane RTUNE override/control values.
- `C20_PHY_CR2_RAWLANE1_DIG_RX_PCS_XF_*`: RX PCS lane input/override/output handshake and context configuration. Fields cover reset/request/ack, power state, low-power detect, rate, width, DFE bypass, adaptation request, margining controls, margin IQ/VDAC direction and values, recalibration bank selection, equalizer settings, CDR/VCO settings, signal-detect thresholds, termination, DCC/VREG bypass, continuous adaptation/off-cancellation, and RX unique ID.
- `C20_PHY_CR2_RAWLANE1_DIG_RX_FW_XF_*`: RX firmware-facing transfer macros for reset/request, power/rate/width/DFE override, adaptation request, delta IQ, RX valid override, adaptation ACK/FOM, TX pre/main/post direction hints, RX clock enables/resets, and RX-valid firmware output.
- `C20_PHY_CR2_RAWLANE1_DIG_RX_IRQ_CTL_*`: RX interrupt mask, status, and clear macros for reset, request, rate, power state, adaptation request/disable, termination control, margin IQ/VDAC start, margin error clear/init/finish/global events.
- `C20_PHY_CR2_RAWLANE1_DIG_RX_CTL_*`: RX controller controls/status for termination code, off-cancellation/adaptation status, adaptation mode/selection/overrides, PPM drift, CDR detect, PMA misc control, FOM/reference error measurements, IQ/phase adjustment data, margin delta/status/error, FSM controls, rate IRQ acknowledge, IQ code read/write, and phase-adjust update enable.
- `C20_PHY_CR2_RAWLANE1_DIG_FSM_*`: lane 1 firmware FSM override/debug/control macros. Fields include FSM override, jump bank, breakpoints, address/status monitors, firmware config stage, scratch registers 0-11, CR lock, fast-path controls, calibration skip controls, startup/continuous adaptation skip controls, margining skip, and RX calibration status.
- `C20_PHY_CR2_RAWLANE2_DIG_TX_*`: the same TX PCS, TX FW, TX IRQ, TX controller, and TX PMA macro families repeated for raw lane 2.
- `C20_PHY_CR2_RAWLANE2_DIG_RX_PCS_XF_*` and early `C20_PHY_CR2_RAWLANE2_DIG_RX_FW_XF_*`: raw lane 2 RX PCS context/handshake/equalization/margining macros and the beginning of RX firmware-facing macros through `TXPRE_DIR`; line 141672 begins `TXMAIN_DIR` but its fields are not included.

Most registers in this slice are 16-bit field maps with masks in `0x....L` form. Multi-bit fields use contiguous masks, while single-bit command/status fields use one-bit masks with matching shifts.

## Control Flow

There is no runtime control flow in this header slice. The preprocessor constants are substituted into code compiled elsewhere.

The implied consumer flow is:

1. Driver code selects a C20 PHY CR2 raw lane and a register address from a sibling ASIC register header.
2. It combines that address with the `__SHIFT` and `_MASK` macros in this file through generated register helper macros.
3. It performs MMIO reads, writes, or read-modify-write operations to program lane TX/RX PCS, firmware transfer, interrupt, controller, PMA, or FSM state.
4. The hardware block observes command bits such as reset/request/clear/override enables and reports status bits such as ACK, IRQ, calibration, margining, adaptation, RTUNE, CDR, or VREADY state.

This chunk itself performs no MMIO, validation, polling, locking, branching, or waiting.

## State And Data Effects

The macros have no direct side effects. They describe the bit layout of hardware state manipulated by other AMDGPU display code.

Represented state includes:

- Lane 1 and lane 2 TX PCS state: PCS reset/request/ack handshakes, power state, lane data/clock readiness, MPLL selection/state, receiver-detect, deskew, recalibration, context selection, and TX context parameters.
- Lane 1 and lane 2 TX firmware state: firmware transfer reset/request/ack, lane number, VREADY, loopback, TX pre/main/post cursor settings, and selected power/rate controls.
- Lane 1 and lane 2 TX interrupt state: event masks, event enable flags, latched event bits, and write-clear fields.
- Lane 1 and lane 2 TX PMA state: RTUNE request/control/result, receiver-detect result, PMA busy/status indicators, and supervisor/lane override paths.
- Lane 1 and lane 2 RX PCS state: equalization and adaptation parameters, DFE bypass, CDR/VCO configuration, signal detect thresholds, margining controls/status, recalibration bank, RX context selection, and RX output ACK.
- Lane 1 and early lane 2 RX firmware state: reset/request/ack, RX valid override, adaptation ACK/FOM, TX direction feedback, and RX clock enable/reset controls.
- Lane 1 RX controller and FSM state: adaptation/margining measurements, phase/IQ controls, FSM state and debug registers, scratch registers, and many calibration fast/skip controls.

Correct behavior depends on each mask matching the hardware field width and each shift matching the mask's least significant bit. The generated header provides no local static assertions or semantic checks.

## Dependencies

This chunk depends on surrounding generated AMD ASIC register infrastructure:

- File-level include guards, comments, generation metadata, and earlier/later macro groups are outside this line range.
- Register address macros for the named registers are in sibling generated ASIC register headers, not in this `_sh_mask.h` slice.
- Downstream AMDGPU display/PHY code supplies the register access helpers that combine addresses, masks, and shifts into actual MMIO operations.
- Hardware sequencing rules for reset/request/ack, IRQ clear, calibration skip, adaptation, RTUNE, CDR, and margining are not present here; they must come from driver logic or hardware documentation.
- Lane 1 and lane 2 groups are mechanically related to adjacent raw-lane chunks. Cross-lane consistency is an external invariant of the generator.

## Risks And Invariants

- The range ends on a register comment (`C20_PHY_CR2_RAWLANE2_DIG_RX_FW_XF_TXMAIN_DIR`) without its definitions, so any consumer or report merger must not treat that group as complete in this chunk.
- TX and RX transfer groups contain paired normal and override fields such as value plus `*_OVRD_EN`. Writing a value mask without the corresponding override-enable bit may have no effect; setting override-enable unintentionally can bypass hardware or firmware ownership.
- Handshake fields such as `RESET`, `REQ`, and `ACK` occur across PCS and firmware-facing groups. Mixing input, output, and override-output masks can produce stuck handshakes or false completion checks.
- IRQ status, enable, mask, and clear groups use very similar names. Incorrectly using a clear mask while composing status or enable writes can drop latched hardware events.
- Lane 1 and lane 2 macros are nearly identical except for the `RAWLANE1`/`RAWLANE2` token. Copy/paste or generated-name drift can compile cleanly while programming the wrong physical lane.
- Calibration and adaptation skip/fast macros in the FSM section affect analog PHY bring-up and continuous calibration. Incorrect fields may produce link instability without obvious compile-time failure.
- PMA/PCS/FW names expose different ownership domains for the same physical lane. Consumers must preserve the intended sequencing between firmware-facing transfer registers, PCS context fields, PMA tuning registers, and controller/FSM status.
- Reserved masks are present throughout the chunk. Read-modify-write paths should avoid treating reserved fields as programmable features.
- All visible masks use the generated `L` suffix style. Mechanical rewrites should preserve constants exactly to avoid changing type expectations in macro expressions.

## Unresolved Cross-Chunk References

- Lines before `139236` contain `C20_PHY_CR2_RAWLANE1_DIG_TX_PCS_XF_LANE_*` and `C20_PHY_CR2_RAWLANE1_DIG_TX_PCS_XF_OVRD_IN_0`, which complete the lane 1 TX PCS setup immediately preceding this chunk.
- Lines after `141672` contain the actual definitions for `C20_PHY_CR2_RAWLANE2_DIG_RX_FW_XF_TXMAIN_DIR`, followed by `TXPOST_DIR`, RX clock control, RX output, lane 2 RX IRQ/controller/FSM groups, and likely later raw-lane definitions.
- Register address definitions and any generated register lists that bind these field macros to offsets are outside this chunk.
- The code that sequences C20 PHY CR2 lane bring-up, interrupt handling, firmware transfer handshakes, adaptation, margining, and calibration is outside this header range.
- Hardware documentation or the generator input database is required to independently verify whether the repeated lane 1/lane 2 masks and shifts are semantically correct.
