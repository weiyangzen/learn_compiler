# Chunk Research: chunk_15bf861f1668_0072

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 173269-175738

## Scope

This chunk is a generated bitfield slice from the DCN 3.2.0 ASIC register shift/mask header. It contains only C preprocessor constants for C20 PHY CR3 raw-lane digital registers, using the standard generated naming pattern:

- `C20_PHY_CR3_RAWLANE*_...__FIELD__SHIFT`
- `C20_PHY_CR3_RAWLANE*_...__FIELD_MASK`

The range starts in the middle of the `C20_PHY_CR3_RAWLANE1_DIG_RX_FW_XF_IN_0` register block: line 173269 is only the trailing `RESERVED_15_6_MASK` macro for that prior block. It then completes the RAWLANE1 receive firmware, receive IRQ/control, RX PMA transfer, and lane FSM groups through `C20_PHY_CR3_RAWLANE1_DIG_FSM_RX_CAL_STATUS`. From line 174101 onward it defines the corresponding RAWLANE2 digital TX PCS/FW/IRQ/control/PMA groups, RX PCS/FW/IRQ/control/PMA groups, and lane FSM groups, ending cleanly at `C20_PHY_CR3_RAWLANE2_DIG_FSM_RX_CAL_STATUS`.

There are no functions, structs, enums, inline helpers, include directives, or executable statements in this requested range. The visible API is the macro namespace consumed by AMD display PHY register access code.

## APIs And Data Defined

The chunk defines compile-time constants for 16-bit register fields. Each register comment introduces a block, followed by paired `__SHIFT` and `_MASK` definitions for the fields in that register. Most masks end with `L`, for example `0x0001L`, `0xFFFEL`, or `0xFC00L`, matching the generated style used by the rest of the header.

Major RAWLANE1 groups visible in this range:

- `C20_PHY_CR3_RAWLANE1_DIG_RX_FW_XF_*`: receive firmware transfer handshake, override output, adapt acknowledge/FOM, TX pre/main/post direction outputs, RX clock control, and ACK output fields.
- `C20_PHY_CR3_RAWLANE1_DIG_RX_IRQ_CTL_*`: IRQ masks, IRQ enable flags, one-bit IRQ status registers, and corresponding clear registers for RX reset/request/rate/pstate/adapt/term-control/margin events.
- `C20_PHY_CR3_RAWLANE1_DIG_RX_CTL_*`: receive control/status fields for termination code, off-channel continuous status, adaptation status/mode/select, PPM drift, CDR detection, PMA misc control, adaptation FOM/reference errors, IQ and phase-adjust values, margin deltas/status/errors, FSM control, rate IRQ ACK, and IQ/phase-update accessors.
- `C20_PHY_CR3_RAWLANE1_DIG_RX_PMA_XF_*`: PMA-side RX transfer input/output and override output fields.
- `C20_PHY_CR3_RAWLANE1_DIG_FSM_*`: FSM override/jump/control, breakpoint/address/status monitors, firmware stage/scratch registers, CR lock, fast-mode controls, skip/fast calibration gates for TX and RX startup/continuous flows, and RX calibration status.

Major RAWLANE2 groups visible in this range:

- `C20_PHY_CR3_RAWLANE2_DIG_TX_PCS_XF_*`: TX PCS lane loopback/link-number inputs, reset/request/PSTATE/LPD/data/invert/clock/beacon/MPLL inputs and overrides, master MPLL state, detect-RX request/result, deskew, recalibration, context selection, ACK output, and TX context configuration fields.
- `C20_PHY_CR3_RAWLANE2_DIG_TX_FW_XF_*`: TX firmware transfer overrides and input/output handshakes, PSTATE/rate/swing/pre/main/post/cursor and lane-number fields.
- `C20_PHY_CR3_RAWLANE2_DIG_TX_IRQ_CTL_*`: TX reset-return request, TX IRQ masks/enables, status and clear fields for rate/reset/request, RX-to-TX parallel loopback enable/disable, RTUNE, term-control, and lane transceiver mode.
- `C20_PHY_CR3_RAWLANE2_DIG_TX_CTL_*` and `C20_PHY_CR3_RAWLANE2_DIG_TX_PMA_XF_*`: TX FSM/clock control, status/ACK/power-up/calibration fields, lane/supervisor PMA transfer overrides, RTUNE controls, and PMA input/output handshakes.
- `C20_PHY_CR3_RAWLANE2_DIG_RX_PCS_XF_*`: RX PCS reset/request/PSTATE/LPD/data/invert/CDR/adaptation/margin inputs, override inputs, ACK output, equalization/DFE/CDR/rate/width/signal-detect/termination/context configuration fields, and unique ID.
- `C20_PHY_CR3_RAWLANE2_DIG_RX_FW_XF_*`: RX firmware reset/request/PSTATE/LPD/rate/width/DFE/adaptation/delta-IQ handshakes, RX-valid override, adaptation ACK/FOM, TX cursor direction outputs, RX clock control, and ACK output.
- `C20_PHY_CR3_RAWLANE2_DIG_RX_IRQ_CTL_*`, `C20_PHY_CR3_RAWLANE2_DIG_RX_CTL_*`, `C20_PHY_CR3_RAWLANE2_DIG_RX_PMA_XF_*`, and `C20_PHY_CR3_RAWLANE2_DIG_FSM_*`: RAWLANE2 versions of the receive IRQ, control/status, PMA transfer, and FSM calibration/skip/status blocks also present for RAWLANE1.

The field widths are encoded by the masks rather than separate metadata. Examples visible in the chunk include one-bit handshake/IRQ/skip fields, two-bit or three-bit controls such as PSTATE/RATE/WIDTH and direction fields, wider status/configuration fields such as `PPM_DRIFT`, `FOM`, `CNTX_SEL`, `MARGIN_IQ`, `MARGIN_VDAC`, `VCO_LD_VAL`, and full-width scratch fields.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is the generated register-block ordering in the header.

The consuming flow is indirect:

1. DCN 3.2.0 display or PHY code includes this header together with matching address/offset headers.
2. Register table macros or field update helpers paste a symbolic register and field name into the generated `__SHIFT` and `_MASK` macro names.
3. MMIO update helpers use the mask to clear/select the field and the shift to position field values.
4. Hardware behavior changes when the consumer writes the corresponding C20 PHY CR3 lane registers.

Because the macros describe field layout, a bad shift or mask affects control flow in later hardware-facing code by programming or reading the wrong bits. This is especially important for reset/request/ACK handshakes, IRQ mask/clear fields, lane power/rate/width controls, clock enables, adaptation requests, margining, and FSM skip/fast controls.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants are compile-time data that control how other code accesses mutable hardware state.

Hardware state represented by the visible fields includes:

- RAWLANE1 and RAWLANE2 RX/TX firmware and PCS handshake state: reset, request, ACK, PSTATE, low-power detect, data enable, invert, rate, width, lane link number, and context select.
- PLL, clock, deskew, and power-related controls: MPLL enables/states, CDR SSC, CDR/VCO configuration, RX clock enables/resets, DIV16P5 clock enable, VBOOST/IBOOST, VREG bypass, and power-up completion bits.
- RX adaptation and equalization state: DFE bypass/taps, CTLE/AFE/VGA/ATT settings, adaptation select/mode, continuous adaptation, adaptation FOM/reference-error fields, IQ/phase adjustment fields, and delta-IQ.
- RX margining state: margin IQ/VDAC requests, margin in-progress/error-clear/status/error fields, margin IRQs, and skip margining control.
- IRQ state: mask bits, enable bits, status bits, and write-to-clear style clear bits for TX and RX events.
- FSM and firmware state: jump-bank/control/override fields, memory breakpoint and monitor fields, status monitor bits, firmware scratch registers, CR lock, fast-mode controls, calibration skip gates, and reset-calibration completion.
- PMA transfer state: override and normal transfer inputs/outputs between digital PCS/FW/control logic and PMA lane/supervisor blocks.

Reserved fields are also exposed as macros. Consumers should preserve reserved bits unless the hardware programming sequence explicitly requires otherwise; generated reserved masks document occupied bit positions, not necessarily writable software API fields.

## Dependencies

- This header depends on the generated AMD ASIC register database for DCN 3.2.0. The authoritative register layout is external to this chunk.
- Consumers depend on exact macro spelling and the `REGISTER__FIELD__SHIFT` / `REGISTER__FIELD_MASK` convention. Token-pasting register field helpers will fail to compile if a generated name changes.
- Correct use requires matching register address definitions from the corresponding DCN 3.2.0 offset/address headers. This chunk only gives field positions inside registers, not register MMIO offsets.
- The macros are intended to be used with AMD display MMIO helpers and register-field update macros that combine an address, a mask, and a shift.
- The RAWLANE1/RAWLANE2 duplication implies dependency on per-lane register address blocks elsewhere in the same generated header family. Field layouts are highly regular across lanes, but the lane prefix is part of the API contract.

## Risks And Invariants

- The primary invariant is generated-register-map fidelity. A one-bit error in a mask or shift can program the wrong hardware field while still compiling cleanly.
- Macro names are ABI-like within the driver source. Renaming a field, changing a lane number, or altering suffix order can break token-pasting consumers.
- Shift/mask pairs must remain consistent. For example, a multi-bit field such as `RATE`, `WIDTH`, `CNTX_SEL`, `MARGIN_IQ`, `MARGIN_VDAC`, or `VCO_LD_VAL` must have a mask whose bit range matches its shift and intended width.
- One-bit IRQ status and clear registers are repetitive and easy to confuse. Mixing status macros with `_CLR` macros could acknowledge or clear the wrong event.
- RAWLANE1 and RAWLANE2 blocks are intentionally similar. Copying a RAWLANE1 prefix into RAWLANE2, or vice versa, would compile if referenced consistently in the wrong place but target the wrong lane field.
- Reserved masks cover high unused bits in many 16-bit registers. Software should not treat `RESERVED_*` definitions as permission to write arbitrary values into those bits.
- FSM skip/fast controls can bypass calibration and adaptation stages. Incorrect masks for these fields could create display link training or PHY initialization failures that are difficult to diagnose from normal software logs.
- The chunk begins with a single trailing macro from a register block whose comment and earlier fields are outside the range. Chunk-local validation must not require that first visible macro to have its full block context.

## Unresolved Cross-Chunk References

- The full `C20_PHY_CR3_RAWLANE1_DIG_RX_FW_XF_IN_0` block starts before line 173269; only its `RESERVED_15_6_MASK` line is visible here.
- Earlier chunks likely contain RAWLANE1 TX PCS/TX FW/TX IRQ/TX CTL/TX PMA and the beginning of RAWLANE1 RX PCS/FW definitions. This chunk cannot verify whole-lane symmetry for RAWLANE1.
- Later chunks may continue with RAWLANE3 or additional PHY CR3/common register groups. This chunk cannot determine whether all lane instances share identical field layouts.
- Register offsets and base indices for these field definitions are outside this chunk, so absolute MMIO addresses and lane address strides cannot be confirmed here.
- The C code paths that use these fields are outside the generated header. Field semantics such as write-one-to-clear behavior, read-only status, reset values, and required sequencing must be confirmed in consumer code or hardware documentation.
