# Chunk Research: chunk_0f2d18a98f8c_0008

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 16702-19128

## Scope

This chunk is a generated AMD DPCS 4.2.0 register shift/mask header slice. It contains preprocessor constants only: 2,082 `#define` entries across 345 visible register comment blocks. The definitions are split between 1,036 `__SHIFT` constants and 1,046 `_MASK` constants, with no C functions, structs, enums, includes, conditionals, or executable statements in the requested range.

The chunk covers:

- The tail of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1`.
- RAWLANE3 PCS transfer, FSM, IRQ, PMA, TX control, RX control, and ATE-related register fields.
- Full RAWAONLANE0 and RAWAONLANE1 always-on lane field groups.
- The first part of RAWAONLANE2 always-on lane field groups, ending mid-register at `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0`.

## APIs

The API surface is the macro namespace exposed to AMD DRM code that includes this generated header. Each hardware bitfield is represented by a pair of constants:

- `DPCSSYS_CR0_<block>__<field>__SHIFT` gives the bit position.
- `DPCSSYS_CR0_<block>__<field>_MASK` gives the already-shifted bit mask, usually as a 16-bit `L` literal.

Visible register groups include:

- RAWLANE3 PCS transfer fields for RX override/input/output handshakes, RX PCS input/output status, adaptation acknowledgement/FOM, TX pre/main/post direction, lane number, reserved registers, ATE override controls, RX EQ override values, RX phase-2 calibration, master MPLL loop selection, and TX override values.
- RAWLANE3 FSM fields for override/jump control, memory address monitor, state monitor, fast calibration/adaptation flags, common calibration status, CR locks, TX DCC flags/status, OCLA controls, TX EQ update flag, and RX IQ phase offset.
- RAWLANE3 IRQ fields for RX reset/request/rate/pstate/adaptation, phase-2 calibration request/disable, lane transceiver mode, lane RX-to-TX serial loopback enable, DCC on-demand, TX reset/request, per-event clear bits, and IRQ mask registers.
- RAWLANE3 PMA transfer fields for lane MPLL enable override/input/output, supervisor PMA signals, TX and RX PMA override/input fields, lane retune control, MPHY override/status, and RX adaptation override output.
- RAWLANE3 TX/RX control fields for TX FSM/clock/DCC/OCLA, RX FSM/loss-of-signal masking, RX data enable override, off-cancel/adapt continuous status, and UPCS OCLA.
- RAWAONLANE0/1 and partial RAWAONLANE2 always-on lane fields for analog adaptation readings, DFE offsets/reference levels, phase adjustment, MPLL coarse tuning and disable, init power-up status, fast flags, common calibration status, TX/RX disable override, signal detect filtering/calibration, RX PMA overrides, calibration code readouts, DCC code banks, firmware config bits, lane transceiver mode, and RX signal detect/TX DCC config.

These macros are intended to be consumed by register access helpers elsewhere, typically by combining a field value with its `__SHIFT` and `_MASK` constants during read-modify-write or decode operations.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A comment names a register block.
2. One or more `__SHIFT` macros define bit positions for that register's fields.
3. Matching `_MASK` macros define the bit masks for the same fields.
4. Reserved fields are explicitly represented where the hardware map allocates unused bits.

The order matters for human and generator readability, but the C preprocessor exposes all macros independently after inclusion.

## State

The state represented here is hardware state in the DPCS register file, not in-memory software state. The visible fields describe:

- Control and override state: resets, requests, data enable, termination controls, MPLL lane enable/disable, TX/RX disable, ATE override enables, MPHY overrides, and FSM override/jump controls.
- Handshake/status state: ACK bits, adaptation ACK/FOM, FSM command readiness and ALU/wait flags, calibration init/done flags, TX DCC status, init power-up done, common calibration done, signal detect outputs, and RX PMA status bits.
- Calibration/adaptation state: RX adaptation ATT/VGA/CTLE/DFE taps, DFE and slicer offsets, phase adjustment maps, fast-calibration flags, VREF/signature-detect calibration codes, RX DCC calibration ICM/IDF/QCM/QDF code fields, and TX DCC bank address/data/control fields.
- Interrupt state: raw IRQ bits, clear bits, and mask bits for RX/TX request/reset and lane-related events.

Most registers in this chunk are 16-bit layouts, as shown by masks such as `0x0000FFFFL`, `0x0000FF00L`, and `0x0000FFFEL`. Some fields span multiple bits, including 7-bit reference load values, 10-bit DCC calibration codes, 13-bit VCO load values, and multi-bit EQ/DFE/termination settings.

## Dependencies

This chunk has no local include dependencies and no direct dependency on C symbols. Its practical dependencies are external:

- Address/offset headers or register tables must provide the register addresses corresponding to these shift/mask names.
- Callers must know each field's hardware semantics, legal values, access type, and side effects; this header only gives bit positions and masks.
- The macros assume the broader generated namespace remains consistent across adjacent chunks, especially for repeated RAWAONLANE0/1/2 blocks and RAWLANE3 PCS/PMA/FSM/IRQ blocks.
- Reserved-bit macros imply callers should preserve or avoid modifying reserved bits during writes unless hardware documentation says otherwise.

## Risks

- The chunk starts and ends inside register definitions. A consumer reading only this chunk would miss the leading shift definitions for `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1` and the trailing definitions for `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0`.
- Generated headers are sensitive to exact macro spelling. Visible names include hardware/generator spellings such as `RX_PMA_SQ_CTRL_TRESH` and `RX_SIGDEF_HF`; downstream code must use the emitted names exactly.
- Mask/shift mismatches would silently corrupt hardware register programming. This chunk provides no validation that each mask width matches its shift and intended field width.
- Many fields control resets, calibration, DCC, signal detect, PMA, or lane mode behavior. Incorrect writes could affect link training, display connectivity, power state transitions, interrupt handling, or test/ATE behavior.
- Reserved fields are explicitly named and masked. Accidentally writing full literal values instead of field-masked values could set reserved bits.
- Repeated lane blocks are structurally similar but lane-qualified. Copy/paste between RAWAONLANE0, RAWAONLANE1, and RAWAONLANE2 can easily target the wrong lane if the macro prefix is changed incorrectly.

## Unresolved Cross-Chunk References

- Lines 16690-16701, outside this chunk, contain the start of `DPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_RX_OVRD_IN_1`, including shifts for reset, request, RX LOS threshold, adaptation, off-cancel, and continuous override fields. This chunk begins at the reserved shift and then lists the masks for the whole register.
- Lines 19129-19131, outside this chunk, complete `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_IDF_CODE_0` with the reserved shift and both masks. This chunk includes only `RX_DCC_CAL_IDF_CODE__SHIFT`.
- RAWAONLANE2 is incomplete in this chunk compared with the full RAWAONLANE0 and RAWAONLANE1 blocks. Later chunks likely continue the RAWAONLANE2 DCC code, TX DCC, MPLL, signal-detect, firmware, lane mode, and config registers.
- Address definitions, access helpers, and any register programming sequences are not visible in this chunk, so side effects and legal programming order must be resolved from adjacent headers and driver code.
