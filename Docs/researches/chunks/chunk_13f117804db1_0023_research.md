# Chunk Research: chunk_13f117804db1_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 53462-55937

## Scope

This chunk is a generated-style slice of the AMD DPCS 4.2.3 shift/mask header. It contains preprocessor constants only: 2,112 `#define` lines and 364 visible register-comment markers in the requested range. There are no C functions, structs, enums, storage objects, inline helpers, conditionals, includes, or executable statements.

The range begins inside the `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` register definition: the first five field shifts and the register comment are before the requested line range, while the reserved shift and all masks are inside the chunk. It then covers a large tail of the `RAWLANE3` digital PCS/FSM/IRQ/PMA/TX/RX register field map, complete `RAWAONLANE0` and `RAWAONLANE1` always-on analog lane field maps, and most of the `RAWAONLANE2` always-on analog lane field map. The range ends inside `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN`, after two shift definitions but before the reserved shift and masks.

## APIs And Data Defined

The exported API surface is the global macro namespace used by DPCS register programming code:

- `DPCSSYS_CR2_<BLOCK>__<FIELD>__SHIFT`: field bit position.
- `DPCSSYS_CR2_<BLOCK>__<FIELD>_MASK`: field bit mask.

Visible register families:

- `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_*` fields for lane 3 PCS transmit/receive handshakes, override inputs/outputs, PCS inputs/outputs, RX adaptation status, TX pre/main/post direction readback, lane number, reserved registers, ATE overrides, RX equalization deltas, termination controls, RX phase calibration, master MPLL loop, and additional RX/TX override groups.
- `DPCSSYS_CR2_RAWLANE3_DIG_FSM_*` fields for FSM override control, memory/status monitors, fast RX startup/adaptation/calibration bypass controls, supply/TX/RX fast-state status, continuous calibration/adaptation status, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update, common calibration status, and RX IQ phase offset.
- `DPCSSYS_CR2_RAWLANE3_DIG_IRQ_CTL_*` fields for RX/TX reset and request IRQs, rate/pstate/adaptation IRQs, lane transceiver-mode IRQs, phase-2 calibration IRQs, loopback IRQs, DCC on-demand IRQs, clear registers, and IRQ mask registers.
- `DPCSSYS_CR2_RAWLANE3_DIG_PMA_XF_*` fields for lane/supply/TX/RX PMA override and PMA input signals, receiver adaptation override output, MPHY override state, and lane RTUNE control.
- `DPCSSYS_CR2_RAWLANE3_DIG_TX_CTL_*` and `DPCSSYS_CR2_RAWLANE3_DIG_RX_CTL_*` fields for TX/RX FSM control, TX clock control, DCC/continuous adaptation status, LOS mask control, RX data-enable override, and OCLA/UPCS observation controls.
- `DPCSSYS_CR2_RAWAONLANE0_DIG_*`, `DPCSSYS_CR2_RAWAONLANE1_DIG_*`, and `DPCSSYS_CR2_RAWAONLANE2_DIG_*` fields for always-on analog lane telemetry and controls. Each lane block includes AFE/DFE offsets, adaptation FOM/done/status, DFE reference levels and taps, phase adjustment, MPLL coarse tune/status/disable, fast calibration flags, common calibration status, TX/RX disable overrides, LOS and signal-detect controls, RX PMA squelch/termination/sigdet overrides, calibration code registers, RX/TX DCC code/bank registers, MPLL background control, signal-detect output override/input readback, firmware config/calibration fields, lane transceiver mode override/readback, and RX/TX DCC/sigdet configuration.

The constants are 16-bit field layouts in this chunk; masks are expressed with `L` suffixes and generally use values from `0x0001L` through `0xFFFFL`. Several multi-bit fields are packed with adjacent enable bits, for example RX override fields with `*_OVRD_VAL` plus `*_OVRD_EN`, fast flag bit vectors, DCC calibration code fields, and firmware config byte lanes.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated register-map order:

1. Finish the already-open `RAWLANE3` TX override output register.
2. Define lane 3 PCS RX/TX, FSM, IRQ, PMA, TX control, RX control, and ATE/extended PCS field masks.
3. Define the complete `RAWAONLANE0` always-on analog lane block.
4. Define the complete `RAWAONLANE1` always-on analog lane block.
5. Define most of the `RAWAONLANE2` always-on analog lane block, ending mid-register.

Runtime sequencing, polling, and error handling are external to this header. Consumers choose these fields when composing values for MMIO reads/writes against matching DPCS offset macros.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, take locks, or emit code.

The constants indirectly define hardware state transitions when used by AMDGPU register helpers. Incorrect definitions here could affect:

- Lane 3 PCS handshakes and overrides for RX/TX reset, request, data enable, loopback, adaptation, rate, width, pstate, low-power detect, clock sync, VCO/reference load values, and equalization controls.
- Lane 3 FSM and IRQ state observation/masking/clear behavior for reset/request/rate/pstate/adaptation/phase-calibration events.
- Lane 3 PMA interface control for transmitter, receiver, supply, MPHY, RTUNE, and adaptation signals.
- Always-on analog lane calibration and telemetry for lanes 0, 1, and 2, including AFE/DFE offsets, DCC calibration, signal detect, squelch, termination, VREF, MPLL, lane mode, firmware configuration, and fast-calibration bypass flags.

Reserved masks are part of the visible data contract. Consumers doing read-modify-write operations must avoid treating reserved fields as safe software-controlled state unless hardware documentation explicitly allows it.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` supplies matching `ixDPCSSYS_CR2_*` register offset macros, for example lane 3 PCS RX override offsets around `0x3305` and `RAWAONLANE2_DIG_FW_ADPT_CONFIG` at `0x424c`.
- Other DPCS shift/mask headers such as `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, and `dpcs_4_2_2_sh_mask.h` contain highly similar macro layouts. They are useful comparison points, but consumers must include the ASIC-specific header matching the active register map.
- AMDGPU register access layers and display/link management code depend on this header as register metadata. This file alone does not show call sites, because the macros are typically fed through generated register tables, `REG_SET`/`REG_UPDATE`-style helpers, or ASIC-specific include selections.
- The hardware register database/generator is an external source of truth. The local source proves the generated contract present in the tree, not that every field matches silicon documentation.

## Risks And Invariants

- Boundary risk at the start: lines 53456-53461 contain the `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` comment and non-reserved shift fields, but the requested chunk begins at line 53462. This chunk therefore contains masks for fields whose corresponding shifts are partially outside the range.
- Boundary risk at the end: `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` continues after line 55937 with the reserved shift and all masks. A consumer of only this chunk report should not assume that register is fully visible here.
- The macro namespace is global after inclusion. Mixing incompatible ASIC-generation headers in one translation unit can create duplicate macro definitions or silently use the wrong field layout.
- Shift/mask pairs must stay synchronized. A correct mask with a stale shift, or vice versa, corrupts field encoding while still compiling cleanly.
- Offset and shift/mask headers must stay synchronized. A correct field layout applied to the wrong `ixDPCSSYS_CR2_*` address is still a hardware programming bug.
- The register names are highly repetitive across lanes and generations. Copy/generator drift is hard to review manually because many adjacent blocks differ only by lane number or suffix.
- Many fields are override enables paired with override values. Setting a value bit without its enable bit may be inert; setting an enable bit with an unintended value may force hardware out of its normal FSM-controlled behavior.
- IRQ clear/mask fields are particularly sensitive because naming alone does not reveal write-one-to-clear, level/edge, or read side effects. Those semantics are outside this header.
- Calibration, DCC, signal-detect, MPLL, and DFE/AFE fields can affect link bring-up and signal integrity. Bad values may produce intermittent display failures rather than deterministic software errors.
- Reserved field masks cover large portions of many registers. Read-modify-write code should preserve reserved bits unless the hardware sequence states otherwise.

## Unresolved Cross-Chunk References

- The beginning of `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_OVRD_OUT` is before this range at lines 53456-53461.
- The preceding `DPCSSYS_CR2_RAWLANE3_DIG_PCS_XF_TX_PCS_IN` register is immediately before the range and likely belongs to the same lane 3 PCS transfer interface sequence.
- The remainder of `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_OVRD_IN` is after this range at lines 55938-55941.
- The next `DPCSSYS_CR2_RAWAONLANE2_DIG_LANE_XCVR_MODE_IN`, `RX_SIGDET_CONFIG`, `TX_DCC_CONFIG`, and subsequent lane blocks continue after this chunk.
- File-level license text, include guards, earlier lane/register blocks, later register blocks, and the final `#endif` are outside the requested range.
- Actual access sequences, delays, lock ordering, polling loops, and interrupt handling are unresolved here and must be recovered from consumer driver code and hardware documentation.
