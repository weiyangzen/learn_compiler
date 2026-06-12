# Chunk Research: chunk_5c99a0ae6caa_0016

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 35766-38171

## Scope

This chunk is generated-style AMD DPCS 4.2.2 register field metadata. It exposes C preprocessor constants only: for each visible register comment, one or more `__SHIFT` macros define the bit offset and matching `_MASK` macros define the bit mask. The range contains 2,406 lines, 312 register comment markers, 1,044 shift definitions, and 1,050 mask definitions.

The chunk spans four visible register families:

- `DPCSSYS_CR1_RAWLANE2_DIG_*`: tail of RAWLANE2 digital FSM/IRQ/PMA/TX/RX/PCS field macros.
- `DPCSSYS_CR1_RAWLANE3_DIG_*`: a large RAWLANE3 digital PCS/FSM/IRQ/PMA/TX/RX block.
- `DPCSSYS_CR1_RAWAONLANE0_DIG_*`: RAWAONLANE0 analog-on digital adaptation, calibration, signal-detect, DCC, firmware-config, and lane-mode field macros.
- `DPCSSYS_CR1_RAWAONLANE1_DIG_*`: beginning of RAWAONLANE1 analog-on digital adaptation and calibration field macros.

## APIs

The public API surface is the macro namespace consumed by AMDGPU display/PHY code and related generated register access helpers. No functions, structs, enums, or inline helpers are declared here.

Macro conventions visible in this chunk:

- Register groups are introduced by comments such as `//DPCSSYS_CR1_RAWLANE3_DIG_IRQ_CTL_IRQ_MASK`.
- Field shift constants use `REGISTER__FIELD__SHIFT`, for example `DPCSSYS_CR1_RAWLANE3_DIG_FSM_CR_LOCK__CR_REG_LOCK__SHIFT`.
- Field masks use `REGISTER__FIELD_MASK`, for example `DPCSSYS_CR1_RAWLANE3_DIG_FSM_CR_LOCK__CR_REG_LOCK_MASK`.
- Most registers are 16-bit logical fields, with reserved masks ending at bit 15 such as `RESERVED_15_1_MASK`, `RESERVED_15_2_MASK`, or `RESERVED_15_8_MASK`.
- Several fields use generic generated names such as `data`, `VAL`, or `reserved`; callers need the matching address/header context to understand hardware semantics.

Major API groups:

- RAWLANE2 FSM/IRQ/PMA/control/PCS macros: lock bits, TX DCC status and flags, OCLA enables, IQ phase offset, RX/TX IRQ status and clear bits, IRQ mask registers, PMA transfer override/input/output bits, TX/RX controller bits, and ATE/PCS override fields.
- RAWLANE3 PCS macros: TX/RX PCS override inputs, PCS inputs/outputs, RX adaptation acknowledgements/FOM, TX pre/main/post direction fields, lane number/reserved registers, ATE override inputs, RX EQ override inputs, and RX phase-2 calibration controls.
- RAWLANE3 FSM and IRQ macros: FSM override control, memory/status monitors, fast calibration/adaptation single-bit controls, combined fast flag bitfields, calibration status bits, CR lock bits, DCC flags/status, IRQ status/clear bits, and IRQ mask registers.
- RAWLANE3 PMA/TX/RX control macros: lane/supervisor/MPHY override fields, PMA input/output observation bits, TX FSM/clock/DCC/OCLA controls, RX FSM/LOS/data-enable controls, and continuous OFFCAN/adaptation status bits.
- RAWAONLANE0 and RAWAONLANE1 calibration/adaptation macros: AFE/DFE offsets, IQ adaptation, adaptation FOM/done, phase adjust, MPLL coarse tuning, initial power-up done, adaptation ATT/VGA/CTLE/DFE tap values, slicer controls, and common calibration status.
- RAWAONLANE0-only later groups in this chunk: adaptation control registers `ADPT_CTL_0` through `ADPT_CTL_7`, MPLL disable, `FAST_FLAGS_2`, RCAL status, TX/RX overrides, LOS and signal-detect controls, RX override outputs, VREF/DCC calibration code fields, TX DCC bank address/data/control/config, MPLL bandgap control, firmware MM/adaptation/calibration config, and lane transceiver mode override/input fields.

## Control Flow

There is no executable control flow in this chunk. Preprocessing makes these constants available at compile time; runtime behavior appears only in external code that reads, writes, masks, or shifts hardware register values with these macros.

Logical hardware flow implied by naming:

- FSM macros expose state-machine override, monitor, lock, fast-calibration, and calibration-complete fields.
- IRQ macros expose status bits, clear bits, and mask bits for RX/TX reset/request/rate/pstate/adaptation/phase-calibration/lane-mode/DCC events.
- PMA and PCS override macros expose handoff points between digital control logic and PHY/PCS lanes.
- RAWAON adaptation macros expose calibration outputs and knobs used by RX adaptation, signal detection, DFE, CTLE, VGA, IQ, DCC, and MPLL flows.

## State

This file owns no storage or mutable C state. The state represented is hardware register state encoded as bitfields:

- One-bit status/control fields include reset/request IRQs, clear bits, lock bits, done/init bits, enable/disable bits, and override enables.
- Multi-bit fields include mode, rate, pstate, TX pre/main/post, DFE tap values, CTLE boost/pole, VGA/ATT values, FOM, offset codes, calibration code values, and monitor values.
- Reserved fields are explicitly represented with masks; preserving or avoiding writes to reserved bits is left to callers.
- RAWLANE2 and RAWLANE3 contain parallel lane-specific digital state definitions, while RAWAONLANE0 and RAWAONLANE1 contain analog-on per-lane adaptation/calibration state definitions.

## Dependencies

Direct dependencies are minimal because this is a standalone macro header:

- It depends on C preprocessor inclusion by AMDGPU display/register code.
- It depends on sibling generated headers for register addresses and base indexes; this chunk provides field shifts/masks but not register offsets.
- It depends on consumers applying the macros consistently, usually with AMD register helper idioms that combine a field value with `SHIFT` and `MASK`.
- It depends on the hardware specification for semantic correctness. The generated names and bit positions are not self-validating in this file.

## Risks

- The chunk boundaries split register groups. Line 35766 starts in the middle of `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS`; line 38171 stops after only the `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0__VAL__SHIFT` definition. A per-file reader must merge adjacent chunks to see those full register definitions.
- Macro names are long and mechanically repeated across lanes. Copy/paste or generation errors could silently map a field to the wrong lane or bit, and the compiler would not detect semantic mismatch.
- Reserved masks are exposed as normal macros. Callers that write full register values rather than field-updating can accidentally alter reserved bits unless they preserve read-modify-write behavior.
- Several fields use generic names such as `data`, `VAL`, or `reserved`, increasing reliance on the register prefix and external hardware documentation.
- IRQ status, clear, and mask macros have similar names. Misusing a clear macro where a status or mask macro is expected could acknowledge interrupts unintentionally in runtime code.
- Lane-parallel blocks are only partially visible for RAWLANE2 and RAWAONLANE1 in this chunk; local comparison cannot prove every lane variant is complete or identical.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS` precedes line 35766. This chunk only shows its tail masks for `RESERVED_2`, continuous DCC/VPHUD/VREF calibration bits, `RESERVED_1`, and `TX_SKIP_SUP_CAL`.
- The `DPCSSYS_CR1_RAWLANE2_DIG_*` block clearly began in an earlier chunk and likely has RAWLANE2 PCS/TX/RX definitions before this range.
- `DPCSSYS_CR1_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` begins at line 36345, but comparable RAWLANE3 definitions may start before this chunk in the full file depending on lane ordering.
- `DPCSSYS_CR1_RAWAONLANE1_DIG_ADPT_CTL_0` begins at line 38170 and is incomplete in this chunk; its mask and subsequent RAWAONLANE1 adaptation-control fields continue after line 38171.
- Register address definitions are not present in this `_sh_mask.h` chunk and must be resolved through sibling AMD ASIC register headers.
