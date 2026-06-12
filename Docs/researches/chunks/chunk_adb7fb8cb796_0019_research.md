# Chunk Research: chunk_adb7fb8cb796_0019

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 43873-46363

## Scope and Role

This chunk is a declarative slice of the generated AMDGPU DPCS 3.1.4 shift/mask header. It contains preprocessor constants for DPCSSYS CR2 register fields only: `__SHIFT` macros encode field bit positions and `_MASK` macros encode field masks. There are no C functions, structs, variables, executable statements, branches, loops, or direct register accesses in this range.

The range starts in the middle of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, where only the remaining mask definitions are visible, then covers many `RAWLANE3` PCS/PMA/FSM/IRQ/TX/RX control registers. It then covers repeated `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2` always-on lane status/calibration/control field layouts, and begins the corresponding `RAWAONLANE3` block through the visible part of `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE`.

## Visible APIs

The API surface is the macro namespace exported to AMDGPU register programming code. Visible names follow the generated contract:

- `DPCSSYS_CR2_<REGISTER>__<FIELD>__SHIFT`
- `DPCSSYS_CR2_<REGISTER>__<FIELD>_MASK`

This line range contains 2099 `#define` statements: 1046 shift macros and 1053 mask macros. The uneven count is caused by chunk boundaries that split registers across adjacent chunks.

Major visible register surfaces include:

- `RAWLANE3_DIG_PCS_XF_*`: TX/RX PCS inputs, override inputs/outputs, PCS acknowledgements, RX adaptation acknowledgements/FOM, TX cursor direction readbacks, lane number, ATE overrides, TX/RX termination controls, RX equalization overrides, phase-2 calibration, master MPLL loop control, and extra TX/RX override groups.
- `RAWLANE3_DIG_FSM_*`: override control, memory/status monitors, fast RX startup/adaptation/AFE/DFE/bypass/reference/IQ calibration controls, TX common-mode/RX-detect/RX power-up/VCO wait/VCO calibration controls, continuous calibration/adaptation controls, fast flag/status registers, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common-calibration MPLL/RCAL status, and RX IQ phase offset.
- `RAWLANE3_DIG_IRQ_CTL_*`: interrupt status/clear/mask fields for RX reset, RX request, RX rate, RX P-state, RX adaptation request/disable, lane transceiver mode, RX phase-2 calibration request/disable, lane RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request.
- `RAWLANE3_DIG_PMA_XF_*`: lane/supervisor/PMA/TX/RX/MPHY override and observation fields, lane RTUNE control, and RX adaptation override output.
- `RAWLANE3_DIG_TX_CTL_*` and `RAWLANE3_DIG_RX_CTL_*`: TX/RX FSM controls, TX clock control, TX DCC continuous status, OCLA/UPCS OCLA readout, RX LOS/data enable override controls, and continuous offcan/adaptation status.
- `RAWAONLANE0`, `RAWAONLANE1`, and `RAWAONLANE2`: repeated always-on lane fields for AFE/DFE offsets, RX adaptation readbacks, phase adjust maps, MPLL coarse tune placeholders, power-up done, adaptation done/flags, per-tap DFE adaptation, slicer control, common-calibration status, adaptation control words, MPLL disable, TX/RX override inputs, LOS and signal-detect filter controls, stats, RX override outputs, signal-detect calibration/code, VREF generator enable, calibration codes, RX DCC calibration code banks, TX DCC bank address/data/control, MPLL bandgap control, signal-detect output override/input, firmware adaptation/calibration config, lane transceiver mode override/input, and RX signal-detect configuration.
- `RAWAONLANE3`: the start of the same always-on lane pattern is visible through `INIT_PWRUP_DONE`; the remaining lane-3 adaptation/readback registers continue after this chunk.

## Control Flow

There is no local control flow. The only structure is the generated ordering of comment markers followed by field macros. Runtime behavior is indirect: external AMDGPU code includes this header, combines these masks and shifts with companion register-offset macros, and uses register helper macros or MMIO accessors to compose, update, and decode hardware register words.

Implied external flows include lane reset/request/ack handshakes, TX/RX rate and width programming, RX adaptation and calibration sequencing, phase-2 calibration, FSM monitoring, interrupt masking and clearing, PMA/MPHY override programming, signal-detect filtering/calibration, DCC calibration, MPLL/common-calibration status polling, and lane transceiver mode override. This chunk provides field layout constants only; it does not encode programming order, polling loops, delay requirements, or access permissions.

## State and Data Model

The chunk owns no mutable software state. It describes hardware register state for CR2 lane control and always-on lane status blocks.

State represented by visible fields includes:

- PCS TX/RX state: reset, request, acknowledgement, P-state, low-power detect, width, rate, MPLL selection/enable/state, DETRX request/result, TX beacon, VBOOST/IBOOST, RX CDR/VCO load values, adaptation request/continuous/offcan controls, RX EQ values, termination controls, RX data enable, and loopback controls.
- ATE and override state: many `*_OVRD_VAL` and `*_OVRD_EN` field pairs allow software or test flows to force normally hardware-driven signals. These are visible across PCS, PMA, MPHY, TX/RX, signal-detect, transceiver-mode, and data-enable controls.
- FSM and monitor state: fast calibration/adaptation control bits, memory/status monitor fields, calibration done/fail/timeout flags, lock/status indicators, common-calibration MPLL/RCAL state fields, TX DCC status/flags, and OCLA capture/status fields.
- IRQ state: status bits, clear bits, and mask bits for RX/TX control events and lane calibration/mode transitions.
- Always-on analog/readback state: AFE/CTLE/DFE offsets, RX adaptation values for ATT/VGA/CTLE/DFE taps/IQ, adaptation done flags, RX phase adjust placeholders, slicer control values, signal-detect HF/LF filter/codes/output overrides, RX DCC calibration codes, VREF generator enable, and calibration-code placeholders.
- Power and clock-related state: MPLLA/MPLLB coarse-tune reserved fields, `PH2_PWRUP_DONE`, MPLL disable, MPLL bandgap control wait/delay bits, common-calibration status, TX DCC continuous enable/status, and lane transceiver mode fields.

Most masks are 16-bit-shaped constants with an `L` suffix. Many registers expose reserved high-bit masks such as `RESERVED_15_*`; those are still exported as macros but do not imply safe write semantics.

## Dependencies

- Companion DPCS 3.1.4 offset/address headers provide the register addresses for these field layouts. This `_sh_mask` slice is not useful by itself for MMIO without the matching offsets.
- AMDGPU register helper code depends on exact generated names when using `REG_GET`, `REG_SET`, `REG_UPDATE`, or related field-composition helpers.
- Numeric values depend on AMD's generated ASIC register database for DPCS 3.1.4. The header contains no reset values, access mode annotations, enumerated value meanings, side-effect descriptions, or hardware sequencing rules.
- Conceptual dependencies include DisplayPort/PHY lane training, PCS/PMA handshakes, RX equalization and adaptation, DCC and signal-detect calibration, MPLL/common calibration, interrupt clear/mask semantics, and test/ATE override paths.
- The repeated `RAWAONLANE0/1/2/3` patterns imply instance-parallel lane hardware. Consumers must pair each lane's field macros with the matching lane register offsets rather than assuming masks alone select a lane.

## Risks and Invariants

- This is hardware ABI metadata. A wrong mask or shift can silently set the wrong hardware bit, clear unrelated bits, or cause incorrect status interpretation.
- `__SHIFT` and `_MASK` pairs must stay aligned. Boundary-split registers make this especially important when validating or regenerating this file.
- Macro names are part of the driver-facing API. Renaming a macro can break consumers even if the numeric value is unchanged.
- Override fields are high risk. Setting an `*_OVRD_EN` bit can force hardware away from normal control paths; setting only an `*_OVRD_VAL` bit may have no effect without the matching enable bit.
- Status, clear, mask, control, readback, reserved, and test fields are not distinguished by C type. External code must know whether a field is read-only, write-one-to-clear, latched, timing-sensitive, or reserved.
- Reserved masks are exposed like ordinary masks. Consumers should not infer that reserved bits are safe to write.
- Lane families are highly repetitive. Copy/paste mistakes that mix `RAWLANE3`, `RAWAONLANE0`, `RAWAONLANE1`, `RAWAONLANE2`, and `RAWAONLANE3` symbols can compile while targeting the wrong register instance.
- Calibration, adaptation, reset, request/ack, DCC, signal-detect, MPLL, and PMA/MPHY fields affect live PHY/link behavior. Incorrect programming can disrupt display link training or lane bring-up rather than causing a local software failure.

## Unresolved Cross-Chunk References

- Lines 43873-43880 are only the tail masks for `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`; the comment marker and corresponding shift macros for this register are before the requested range.
- Line 46363 includes `DPCSSYS_CR2_RAWAONLANE3_DIG_INIT_PWRUP_DONE__PH2_PWRUP_DONE_MASK`, but the matching `RESERVED_15_2_MASK` appears at line 46364 outside this chunk.
- `DPCSSYS_CR2_RAWAONLANE3_DIG_RX_ADPT_ATT` and the rest of the lane-3 always-on adaptation/status/control pattern begin after this range.
- Earlier CR2 lane definitions before `RAWLANE3_DIG_PCS_XF_TX_OVRD_IN_1`, and later CR2 lane-3 always-on definitions, are outside this chunk and must be merged by a per-file report if full-file coverage is needed.
- Register offsets, reset values, legal values, access permissions, and actual AMDGPU call sites are outside this `_sh_mask` slice.
