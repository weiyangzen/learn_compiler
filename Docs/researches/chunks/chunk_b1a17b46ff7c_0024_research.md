# Chunk Research: chunk_b1a17b46ff7c_0024

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 54830-57219

## Scope

This chunk is a generated AMD DPCS 4.2.2 register shift/mask header segment. It contains C preprocessor constants and register-name comment banners only; there are no functions, types, global variables, branches, loops, or executable statements in this range.

The range starts in the middle of `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, after that register's comment and shift definitions, and then covers the tail of RAWLANE1 PCS override masks. It then contains full RAWLANE2 and RAWLANE3 CR2 raw-lane digital definitions for PCS, FSM, IRQ, PMA, TX control, and RX control blocks. The range ends at the first two shift definitions for `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`, before the rest of that register and its masks.

Within the requested 2,390 lines, there are 2,105 `#define` constants under 285 visible register comment banners.

## APIs And Data Defined

The exported interface is a macro namespace for bitfield access:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's starting bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field mask value, usually in a 16-bit `0x....L` form for these DPCS registers.

Major register families visible in this chunk are:

- RAWLANE1 PCS tail: final masks for `ATE_TX_OVRD_IN_1`, then master MPLL loop enables, ATE RX override inputs, RX override output, and TX override input 2.
- RAWLANE2 PCS transfer interface: TX/RX override inputs, PCS input/output mirrors, adapt acknowledgements/FOM, TX pre/main/post cursor direction, lane number, reserved registers, ATE overrides, RX EQ override/delta IQ fields, termination controls, and phase-2 calibration request/disable controls.
- RAWLANE2 FSM/status block: override control, memory/status monitors, fast RX startup/adaptation/calibration flags, continuous calibration/adaptation flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common calibration status, and RX IQ phase offset.
- RAWLANE2 IRQ block: interrupt status and clear fields for RX reset/request/rate/pstate/adapt, lane transceiver mode, RX phase-2 calibration, loopback, DCC on-demand, and TX reset/request; includes IRQ mask registers.
- RAWLANE2 PMA transfer block: lane/supervisor/TX/RX override and PMA mirror fields, RTUNE control, MPHY override input/output, and RX adaptation override output.
- RAWLANE2 TX/RX control block: TX FSM and clock controls, TX DCC continuous status, OCLA/UPCS OCLA fields, RX FSM control, LOS mask control, RX data-enable override, OFFCAN/adapt continuous status, and RX UPCS OCLA fields.
- RAWLANE2 ATE PCS tail: ATE RX/TX override groups, master MPLL loop, ATE RX VCO/ref load overrides, RX override output 2, and TX override input 2.
- RAWLANE3 counterpart blocks: the same PCS, FSM, IRQ, PMA, TX control, RX control, and ATE PCS register families are repeated for lane 3 with `RAWLANE3` names.
- RAWAONLANE0 beginning: AFE/CTLE IDAC offsets, RX adaptation IQ/FOM/ATT/VGA/CTLE/DFE values, DFE VDAC/ref-level offsets, phase-adjust values, MPLLA/MPLLB coarse tune values, initial power-up done status, RX adaptation done, and the beginning of fast flag fields.

Common field patterns include value plus override-enable pairs, mirror/status fields named `*_IN`/`*_OUT`, request/acknowledge pairs, interrupt status plus clear registers, masks for reserved bits, and repeated 8-bit or wider `data` fields for adaptation, offsets, and monitor values.

## Control Flow

There is no software control flow in this chunk. The generated order is consistently:

1. A `//DPCSSYS_...` register-name comment.
2. One or more `__SHIFT` macros for fields in that register.
3. Matching `_MASK` macros for those fields.

The implied external flow is in driver code that includes this header: select a register address from the companion offset header, use these shift and mask constants with AMDGPU/DC register helpers, then perform reads, writes, read-modify-writes, polls, or interrupt clears. Any ordering requirements for reset, lane power, MPLL selection, RX adaptation, DCC, phase-2 calibration, or IRQ handling are external to this file.

## State And Side Effects

The macros themselves create no runtime state and have no side effects beyond preprocessor symbol definitions.

When consumed by register access code, these constants describe mutable hardware state for DPCS CR2 lane logic:

- TX/RX PCS state: reset, request, acknowledge, pstate, rate, width, low-power detect, data enable, async data, beacon, loopback, RX valid, LOS LFPS, and termination-related controls.
- PLL and clock state: MPLLA/MPLLB selection, enable/state mirrors, master MPLL loop controls, TX DCC status, TX clock control, and coarse tune values.
- RX adaptation/calibration state: AFE/DFE adapt controls, continuous adaptation/calibration flags, VCO/ref load override fields, IQ/ATT/VGA/CTLE/DFE adaptation values, phase-2 calibration request/disable, and adaptation done/FOM status.
- FSM/monitoring state: fast startup/calibration/adaptation bits, memory/status monitor fields, CR lock, common calibration status, RX IQ phase offset, OCLA/UPCS OCLA observation fields, and initial power-up done status.
- IRQ state: latched interrupt bits, corresponding clear bits, and mask bits for RX/TX control events and lane-specific conditions.
- PMA/MPHY transfer state: supervisor/lane/TX/RX PMA input/output mirrors, PMA override enables/values, RTUNE controls, and RX adaptation override outputs.

The header does not encode whether fields are read-only, write-only, write-one-to-clear, self-clearing, sticky, or require polling delays. Those properties must come from hardware documentation or the driver code using these symbols.

## Dependencies

This `_sh_mask` header depends on matching register offset/address definitions, expected to come from the DPCS 4.2.2 generated offset header in the same ASIC register family, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`.

Runtime users also depend on AMDGPU display register helper macros/functions that combine register offsets with these masks and shifts. Semantic interpretation depends on the generated DPCS 4.2.2 hardware register database or specification; this chunk only gives bit positions and masks.

Neighboring chunks are required for complete register-boundary context because the requested range starts and ends inside register definitions.

## Risks And Invariants

- The chunk begins with masks for `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`; the register comment and shift definitions are in the previous chunk, so a comment-only inventory would miss the first visible register.
- The chunk ends after two `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS` shift macros and before the remaining fields and masks, so that register is incomplete here.
- These generated constants are precision-sensitive. A wrong lane number, register prefix, field spelling, shift, or mask may compile successfully while targeting the wrong hardware bit.
- RAWLANE2 and RAWLANE3 blocks are intentionally repetitive. The repetition should preserve lane identity; deduplicating names or treating lane 2 and lane 3 symbols as interchangeable would be unsafe.
- `RESERVED_*` masks appear throughout. Callers performing read-modify-write operations should preserve reserved bits unless the hardware specification explicitly says otherwise.
- Value/override-enable field pairs recur across PCS, PMA, ATE, MPHY, and adaptation controls. Setting an override value without managing its paired enable bit can leave hardware under normal control, while accidentally leaving an enable bit set can force lane behavior.
- IRQ clear registers likely have edge-sensitive or write-one-to-clear semantics, but this header only exposes bit locations. Code must not infer clearing behavior from the existence of `_CLR` masks alone.
- Status-looking fields such as `ACK`, `DONE`, `RESULT`, `STATUS`, `LOCK`, `FOM`, `OUT`, and monitor fields should not be assumed writable merely because masks are defined.
- PLL, reset, RX detection, DCC, RTUNE, adaptation, and phase-2 calibration fields likely have sequencing/timing constraints outside this header.

## Unresolved Cross-Chunk References

- The previous chunk is needed for the start of `DPCSSYS_CR2_RAWLANE1_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, including its register comment and shift definitions.
- The next chunk is needed for the remainder of `DPCSSYS_CR2_RAWAONLANE0_DIG_FAST_FLAGS`, including later shift fields and all masks.
- Earlier and later chunks likely contain the corresponding RAWLANE0/RAWLANE1 and subsequent RAWAONLANE0/RAWAONLANE* definitions needed to compare lane symmetry and always-on lane coverage.
- The companion DPCS 4.2.2 offset header is required to map these field masks to concrete register addresses.
- Driver source outside this header is required to determine which fields are actively programmed, which are read as status, which IRQ clear bits use write-one-to-clear behavior, and which calibration/PLL/reset operations require ordered delays or polling.
- Hardware documentation or the original generated register database is required to verify reset values, legal enum encodings, access permissions, and safe programming order for PCS/FSM/IRQ/PMA/TX/RX/RAWAONLANE0 fields.
