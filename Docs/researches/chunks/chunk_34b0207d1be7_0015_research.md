# Chunk Research: chunk_34b0207d1be7_0015

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 33378-35765

## Scope

This chunk is a generated register bitfield slice from the AMD DPCS 4.2.2 shift/mask header. It is data-only C preprocessor content: there are no functions, structs, enums, inline helpers, or executable statements.

The range covers part of the `DPCSSYS_CR1` raw-lane register map. It begins in the middle of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`, continues through the rest of `RAWLANE0`, all visible `RAWLANE1`, and the beginning of `RAWLANE2`, then stops in the middle of `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS`.

## APIs And Data Defined

The public API surface is a set of `#define` constants named as:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

These macros describe bit positions and bit masks for 16-bit DPCS register fields. Consumers combine them with the matching register-offset macros from `dpcs_4_2_2_offset.h` to build read/modify/write operations against lane-local DPCS MMIO or indexed-register space.

Visible register groups include:

- `RAWLANE0` tail coverage: PCS/XF RX equalization, termination, phase-2 calibration, FSM control/status/fast-calibration flags, IRQ request/clear/mask registers, PMA override and PMA input/output bridges, TX/RX control status, and late PCS ATE override registers.
- Complete visible `RAWLANE1` coverage in the same pattern: PCS TX/RX override/input/output fields, RX adaptation and FOM fields, lane number and reserved registers, ATE override fields, FSM status and fast flags, IRQ registers, PMA bridge registers, TX/RX control registers, and late PCS ATE override fields.
- `RAWLANE2` early coverage: PCS TX/RX override/input/output fields, RX adaptation/FOM and TX coefficient direction fields, lane number/reserved fields, ATE override fields, RX equalization and termination controls, phase-2 calibration, FSM override/status registers, and early FSM fast-calibration fields through part of `FSM_FAST_FLAGS`.

Common field themes visible in this chunk:

- Override value/enable pairs, usually named `*_OVRD_VAL` and `*_OVRD_EN`, for RX/TX reset, request, data enable, async data, adaptation, loopback, VCO/reference load, AFE/DFE/equalization, termination, and PMA-facing controls.
- Status and monitor fields such as `RX_ADAPT_ACK`, `RX_ADAPT_FOM`, `RX_VALID`, `TX_READY`, `TX_DCC_DONE`, `CMD_RDY`, `ALU_OVFLW`, `WAIT_CNT_EQ0`, `CMNCAL_*_DONE`, and IQ/phase offset values.
- IRQ state, clear, and mask fields for RX reset/request/rate/pstate/adaptation, lane transceiver mode, phase-2 calibration, loopback enable, DCC on-demand, TX reset, and TX request events.
- FSM fields for manual override and observation: jump address, jump enable, command start, override enable, break, memory address monitor, state, lock bits, OCLA/PC enable, and fast calibration/adaptation booleans.
- PMA bridge fields for lane power state, resets, requests, rate, MPLL selection, TX/RX data enables, beacon/low-power signaling, TX coefficients, termination, loopback, receive clock/data/valid status, and MPHY adaptation outputs.

## Control Flow

There is no runtime control flow inside this chunk. The macros influence driver control flow only when included by code that programs DPCS registers.

The typical consuming flow is:

1. A DCN/DPCS implementation includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Register-table or field-helper macros paste symbolic register and field names into `ixDPCSSYS_*`, `*_SHIFT`, and `*_MASK` constants.
3. The driver reads a register, clears the field mask, shifts the desired value by `__SHIFT`, applies `_MASK`, and writes the updated register.
4. Status and IRQ paths read the same fields to poll or acknowledge hardware state.

The chunk therefore affects link bring-up, lane training, calibration, interrupt handling, and test/ATE override behavior indirectly through compile-time constants.

## State And Data Effects

The chunk has no mutable state and performs no reads or writes. Its constants define how consumers interpret and modify hardware register bits.

Hardware state represented by these fields includes:

- Per-lane PCS state for TX/RX resets, requests, power states, rates, widths, data enables, async data, and loopback controls.
- RX adaptation/equalization state, including AFE/DFE enablement, equalization gain/attenuation/DFE tap/CTLE boost, IQ delta, FOM, phase-2 calibration request/acknowledge, and adaptation status.
- Per-lane FSM state and fast-calibration shortcuts for RX startup, AFE/DFE calibration, bypass/reference/IQ calibration, supply calibration, TX common-mode/RX-detect, VCO wait/calibration, continuous calibration/adaptation, DCC/VPHUD/VREF/SIGDET flags, and common calibration status.
- IRQ latch, clear, and mask state for lane events.
- PMA-facing state for TX/RX overrides, PMA inputs/outputs, lane RTUNE, MPHY override/output, and RX adaptation output reporting.

Because these are generated bit definitions, the main data invariant is exact agreement between each `__SHIFT` value and its corresponding `_MASK` value.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it defines the `ixDPCSSYS_CR1_RAWLANE*...` register addresses that pair with these fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` includes both `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`, making DCN 3.1.5 display resource code the visible in-tree consumer for this generated DPCS 4.2.2 map.
- Register access depends on AMD display/DPCS helper macros and MMIO or indexed-register read/write helpers outside this header. This chunk supplies only field-level constants.
- Neighbor generated DPCS/DCN headers define similar lane patterns for other ASIC versions; those similarities are useful for comparison but are not authoritative for DPCS 4.2.2.

## Risks And Invariants

- Token-pasting consumers require exact macro spelling. Renaming a register, field, lane number, or suffix would break builds even if the numeric value were unchanged.
- Numeric changes are high risk. A wrong mask or shift can silently write the wrong bit, especially in packed override registers where adjacent value/enable pairs control resets, requests, or calibration behavior.
- Many fields are hardware-control bits rather than passive status. Incorrect use can force resets, disable RX/TX data, mask or clear interrupts, bypass calibration, alter termination/equalization, or lock CR register/memory access.
- Reserved masks are part of the generated hardware contract. Consumers should avoid setting reserved bits unless an existing hardware sequence explicitly requires it.
- Lane blocks are highly repetitive. Copy/paste or regeneration errors between `RAWLANE0`, `RAWLANE1`, and `RAWLANE2` can compile cleanly while targeting the wrong lane or interpreting a similar register with the wrong field map.
- The chunk is not self-contained at either boundary: the first visible lines are masks without the matching `__SHIFT` definitions in this range, and the final visible register has only part of its mask set in this range.

## Unresolved Cross-Chunk References

- Lines before 33378 contain the start of `DPCSSYS_CR1_RAWLANE0_DIG_PCS_XF_ATE_OVRD_IN`, including its register comment and the earlier shift/mask definitions for RX/TX reset and request fields.
- Lines after 35765 contain the remaining masks for `DPCSSYS_CR1_RAWLANE2_DIG_FSM_FAST_FLAGS`, followed by `RAWLANE2` `FSM_CR_LOCK`, DCC status, OCLA, IRQ, PMA, TX/RX control, and later lane/register groups.
- Field behavior beyond what can be inferred from macro names requires the DPCS hardware specification or the generated register database used to create this header.
- The exact runtime paths that program each field are outside this chunk; this report only identifies the constants and the likely register-control domains visible here.
