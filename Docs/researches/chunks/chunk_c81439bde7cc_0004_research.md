# Chunk Research: chunk_c81439bde7cc_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 7303-9723

## Scope and Role

This chunk is a generated-style AMD DPCS 3.1.4 register bitfield header segment. It contains only C preprocessor constants: `__SHIFT` bit positions and matching `_MASK` values for DPCSSYS CR0 raw-lane digital PCS/PMA/FSM/IRQ/TX/RX-control registers.

The range starts in the middle of `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT`, continues through the remainder of the visible RAWLANE0 PMA/TX/RX-control and ATE override tail, covers a large repeated RAWLANE1 register block, covers the corresponding RAWLANE2 block, and ends inside `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`. It does not implement executable logic; its role is to give AMDGPU DPCS code stable symbolic masks and shifts for composing or decoding MMIO register values.

## Visible API Surface

- The public surface is the macro namespace `DPCSSYS_CR0_RAWLANE{0,1,2}_DIG_*__FIELD__SHIFT` and `DPCSSYS_CR0_RAWLANE{0,1,2}_DIG_*__FIELD_MASK`.
- RAWLANE0 content in this chunk begins with the tail masks for `DIG_PMA_XF_LANE_OVRD_OUT`, then defines PMA supervisor, TX, RX, RTUNE, MPHY, RX-adaptation, TX-control, RX-control, and ATE/PCS override fields through `DIG_PCS_XF_TX_OVRD_IN_2`.
- RAWLANE1 content starts at `DIG_PCS_XF_TX_OVRD_IN` and includes:
  - PCS TX/RX override and PCS input/output registers for pstate, low-power detect, width, rate, MPLL select/enable, TX/RX requests, reset, async/beacon/data enables, loopback controls, RX validity, RX polarity, RX EQ controls, calibration/test enables, termination controls, TX pre/main/post cursor controls, lane numbering, and reserved placeholders.
  - FSM override, status, memory-address monitor, fast RX/TX calibration/adaptation controls, common-calibration status, continuous calibration/adaptation status, flag/status registers, CR lock, TX DCC status, OCLA, TX EQ update, RCAL status, and RX IQ phase offset fields.
  - IRQ status, clear, and mask fields for RX reset/request/rate/pstate/adapt, lane transceiver mode, RX phase-2 calibration, loopback, DCC on-demand, TX reset, and TX request events.
  - PMA interface override/input/output fields for lane MPLL enables, supervisor state, TX/RX request/reset/data/async/beacon/loopback signals, RTUNE request/ack, MPHY PWM/termination/async fields, RX adaptation IQ phase-map override, and TX/RX control status.
- RAWLANE2 repeats the RAWLANE1 PCS, FSM, IRQ, PMA, TX-control, RX-control, and ATE-style field model from `DIG_PCS_XF_TX_OVRD_IN` through `DIG_PCS_XF_ATE_TX_OVRD_IN`.
- The final visible register, `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, is incomplete in this chunk. Only the first shift macros for `DETRX_REQ_OVRD_VAL`, `DETRX_REQ_OVRD_EN`, and `VBOOST_EN_OVRD_VAL` are inside the requested range.

## Control Flow

There is no runtime control flow in this chunk. Consumers include this header and use the macros as compile-time constants in register read/modify/write operations.

The implied usage pattern is:

1. Select a DPCS raw-lane register address from the companion offset header.
2. Use the `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` constants from this file to pack, update, or extract field values.
3. Access the hardware register through AMDGPU register helpers elsewhere in the driver.

Sequencing semantics are only visible by field names and register grouping. PMA request/ack, RTUNE request/ack, IRQ status/clear/mask, FSM calibration flags, TX/RX reset/request controls, and ATE override enable/value pairs imply hardware protocols that must be honored by consumer code outside this chunk.

## State Model

- All state represented here is hardware register state, not C storage. The macros describe bit positions in MMIO registers.
- Register fields are mostly 16-bit wide by mask shape, with reserved fields filling unused high bits. Some PCS/FSM status and monitor fields expose multi-bit state-machine or calibration values.
- Override registers generally use paired `*_OVRD_VAL` and `*_OVRD_EN` fields. Consumers must set value and enable bits consistently to avoid unintentionally forcing hardware signals.
- IRQ registers follow status/clear/mask naming patterns. The clear registers expose write-style clear bits by naming convention, while mask registers expose interrupt enable/suppression fields.
- RAWLANE1 and RAWLANE2 are strongly parallel. Most fields have identical shifts and masks with only the lane number changed in the macro prefix, which supports lane-indexed code generation or lane-specific register programming.
- RAWLANE0 is only partially visible in this range, so lane-wide symmetry cannot be fully established from this chunk alone.

## Dependencies and Integration Points

- This header depends on companion DPCS register-offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`, for actual MMIO register addresses.
- Driver consumers are expected to combine these masks and shifts with AMDGPU register helper macros/functions that perform field packing, extraction, and read/modify/write operations.
- The macro names encode the ASIC register database contract for DPCS 3.1.4. They must remain aligned with other generated DPCS headers and with any code that selects register names by ASIC version.
- PCS/PMA fields integrate with DisplayPort/PHY lane setup, link training, rate/width/power-state transitions, reset handling, loopback or ATE test paths, receiver adaptation, and transmitter equalization.
- FSM and fast-calibration fields integrate with lane bring-up, RX adaptation/calibration, continuous calibration, common MPLL/RCAL status, and diagnostics.
- IRQ fields integrate with interrupt service and polling paths that observe, mask, and clear lane events.

## Risks and Invariants

- This is generated hardware-definition data. Manual edits are fragile and can be overwritten by regeneration or diverge from the ASIC source database.
- A wrong shift or mask can silently program the wrong hardware bit. The risk is amplified by repeated lane blocks where a copy/generator error may look plausible during review.
- The chunk starts mid-register at `RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT`; the matching register comment and early shift/mask fields are in the previous chunk.
- The chunk ends mid-register at `RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`; most of that register's shifts and all visible masks continue after the requested range.
- Reserved masks such as `RESERVED_15_*_MASK` are part of the register layout. Consumers should avoid writing reserved bits unless following an established hardware sequence.
- IRQ clear bits and status bits may have write-one-to-clear or edge-sensitive behavior in hardware. Generic read/modify/write code must not accidentally clear pending events or unmask interrupts.
- Override-enable fields can force low-level lane, MPLL, reset, async, beacon, data-enable, termination, and loopback signals. Incorrect use can disrupt active links or calibration.
- Some macro names intentionally contain repeated words, such as field names ending in `_MASK` followed by the generated `_MASK` suffix in other headers. Tooling must preserve generated names exactly.

## Unresolved Cross-Chunk References

- Lines before 7303 contain the beginning of `DPCSSYS_CR0_RAWLANE0_DIG_PMA_XF_LANE_OVRD_OUT` and earlier RAWLANE0 PCS/FSM/IRQ context.
- Lines after 9723 contain the remainder of `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, including additional shift definitions and masks.
- The companion offset header and any register access helpers are outside this chunk, so this report cannot map fields to numeric register addresses or concrete call sites.
- Whole-file analysis is needed to confirm whether RAWLANE0, RAWLANE1, RAWLANE2, and later lanes are perfectly symmetric across all PCS/PMA/FSM/IRQ groups.
- Hardware sequencing details for calibration, adaptation, power-state transitions, IRQ clearing, ATE overrides, and PMA handshakes are not encoded beyond field names in this chunk.
