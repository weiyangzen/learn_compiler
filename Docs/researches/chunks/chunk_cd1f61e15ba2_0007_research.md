# Chunk Research: chunk_cd1f61e15ba2_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 14536-16961

## Scope

This chunk is a middle slice of the generated DPCS 4.2.3 shift/mask header for AMD GPU display/PHY register fields. It is data-only C preprocessor content: no functions, structs, enums, executable statements, or include-guard boundaries are visible in this range.

The requested range starts inside the `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ` register-field block: the register comment and `__SHIFT` definitions are immediately before this chunk, while the visible first lines contain only that block's mask definitions. The range then covers most of RAWLANE1's remaining digital IRQ/PMA/TX/RX/PCS transfer masks, all of the visible RAWLANE2 PCS/FSM/IRQ/PMA/TX/RX/PCS transfer masks, and the first part of RAWLANE3 PCS/FSM/IRQ/PMA transfer masks. It ends on the comment for `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL`; that register's actual `#define` lines are outside the requested chunk.

Within the exact line range there are 2,140 `#define` directives: 1,069 visible `__SHIFT` macros and 1,071 visible `_MASK` macros. The two-extra mask count is explained by the chunk starting after the shift lines for `RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`. There are 286 visible register-comment headings and 541 visible definitions for `RESERVED_*` fields.

## APIs And Data Defined

The exported API surface is a generated set of preprocessor constants named:

- `DPCSSYS_CR0_RAWLANE<n>_<block>_<register>__<field>__SHIFT`
- `DPCSSYS_CR0_RAWLANE<n>_<block>_<register>__<field>_MASK`

These constants define bit positions and masks for 16-bit DPCS register fields. Most single-bit status, IRQ, clear, acknowledge, and override-enable fields use shift values from `0x0` upward with masks such as `0x0001L`, `0x0002L`, and so on. Wider fields appear for status words, memory address monitors, FSM state monitors, training parameters, PWM/TERM controls, adaptation figure-of-merit, and reserved ranges.

Major visible register families:

- RAWLANE1 IRQ control: RX/TX reset and request IRQ state, RX rate/pstate/adaptation IRQs, clear registers, `IRQ_MASK`/`IRQ_MASK_2`, lane transceiver-mode IRQ, phase-2 calibration IRQs, serial loopback IRQ, and `DCC_ONDMD` IRQ.
- RAWLANE1 PMA transfer and override: MPLL lane/supervisor state overrides, TX/RX request and reset overrides, beacon/async/data-enable controls, PMA acknowledge inputs, retune request/acknowledge, MPHY PWM/termination overrides, and RX adaptation override.
- RAWLANE1 TX/RX control and PCS transfer tail: TX FSM/clock/DCC status and OCLA controls, RX FSM/LOS/data-enable/continuous-calibration status, ATE override inputs, master MPLL loopback, and PCS TX/RX override fragments.
- RAWLANE2 PCS transfer: TX override inputs and PCS inputs/outputs; RX override inputs, PCS inputs, PCS outputs, adaptation acknowledge/FOM, TX pre/main/post direction fields, lane number, reserved scratch fields, ATE overrides, RX equalization delta/IQ overrides, TX/RX termination control, and RX phase-2 calibration fields.
- RAWLANE2 FSM: override control, memory address/status monitors, fast-state timing/control registers for RX startup/adaptation/AFE/DFE/bypass/reference-level/IQ calibration, supervisor/TX common-mode/TX RX-detect/RX power-up/VCO wait/VCO calibration, common-calibration MPLL status, continuous calibration/adaptation/data/phase/AFE controls, fast flags, CR lock, TX DCC flags/status, OCLA, TX EQ update flag, common-calibration RCAL status, and RX IQ phase offset.
- RAWLANE2 IRQ, PMA, TX/RX control, and PCS transfer tail: same repeated functional shape as RAWLANE1, but with `RAWLANE2` prefixes.
- RAWLANE3 PCS and FSM: the same PCS transfer and FSM families visible for RAWLANE2, with `RAWLANE3` prefixes.
- RAWLANE3 IRQ and PMA prefix: IRQ control through TX/RX clear registers, lane/supervisor PMA overrides, TX/RX PMA handshakes, and the heading for PMA lane retune control.

## Control Flow

There is no runtime control flow in this chunk. Control-flow relevance is indirect through compile-time macro expansion in DPCS register access code.

The typical consuming flow is:

1. Driver code includes this `*_sh_mask.h` header together with the matching DPCS offset/address header.
2. Register helper macros paste a symbolic register and field name into these `__SHIFT` and `_MASK` constants.
3. MMIO read/modify/write helpers use the mask and shift to extract or update hardware bitfields.
4. Hardware state machines, interrupt handlers, calibration routines, or diagnostic paths observe the resulting DPCS register values.

The visible macro families imply several hardware control flows: IRQ pending bits are read, matching `_CLR` bits are written to clear latched events, `IRQ_MASK` fields gate event propagation, FSM fast-control fields alter calibration or startup timing, override-value/override-enable pairs force PMA/PCS/TX/RX handshake signals, and acknowledge/status fields are polled by higher-level driver logic.

## State And Data Effects

The chunk itself has no mutable program state and performs no reads or writes. Its constants describe mutable hardware state managed elsewhere.

State represented by visible fields includes:

- IRQ state for RX reset/request/rate/pstate/adaptation, TX reset/request, lane transceiver mode, RX phase-2 calibration, lane RX-to-TX serial loopback, and DCC on-demand events.
- IRQ clear and mask state, including a broad `IRQ_MASK` field covering RX-related and lane-status events plus `IRQ_MASK_2` for TX reset/request events.
- PMA/PCS handshake state: request, reset, acknowledge, data-enable, async, beacon, MPLL enable/state, supervisor state, retune, PWM, termination, and loopback signals.
- RX adaptation and equalization state: adaptation requests/disable events, FOM/status fields, TX pre/main/post direction fields, RX EQ delta/IQ override fields, RX IQ phase offset, and phase-2 calibration controls.
- FSM diagnostic/control state: memory address monitor, current FSM state, calibration/startup fast-path controls, continuous calibration controls, fast flags, CR lock status, TX DCC flags/status, and TX EQ update flags.
- TX/RX lane control status: TX FSM power/request/reset/data-ack state, TX clock/DCC continuous status, RX FSM power/request/reset/data-ack state, LOS mask, data-enable override, and off-cancellation/adaptation continuous status.

Reserved masks are explicitly part of the generated API. Consumers must avoid treating reserved fields as usable controls even though their bit positions and masks are published here.

## Dependencies

- This file depends on the DPCS 4.2.3 generated register database: field names, shifts, masks, and reserved regions are generated hardware contracts rather than hand-authored driver behavior.
- Consumers need the matching DPCS register offset/address header for `DPCSSYS_CR0_RAWLANE*` registers; this chunk only provides per-field bit positions and masks.
- Register access depends on AMDGPU/DRM MMIO helper macros that combine register offsets with these `__SHIFT`/`_MASK` constants for read/modify/write operations.
- Naming symmetry across RAWLANE1, RAWLANE2, and RAWLANE3 is a dependency for token-pasting register tables. A consumer can commonly parameterize only the lane number or register prefix and expect the same field suffixes to exist.
- The meaning of acronyms and signal timing, such as PMA, PCS, MPLL, OCLA, ATE, DCC, RCAL, IQ, FOM, LOS, and RX/TX calibration phases, depends on external hardware documentation or neighboring driver code.

## Risks And Invariants

- Numeric fidelity is the central invariant. A wrong shift or mask can silently read the wrong status bit, clear the wrong IRQ, or force the wrong PHY/PCS override signal.
- Shift and mask pairs must remain aligned. In this chunk, all complete visible field groups follow the normal generated pattern of first listing shifts and then masks, but the range boundaries create incomplete groups at both ends.
- Reserved masks must remain reserved. Accidentally using `RESERVED_*` fields in driver logic can program undocumented hardware bits.
- IRQ state, clear, and mask registers have similar names but different semantics. Confusing `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MSK` fields would compile but could cause lost interrupts, stuck interrupt storms, or unhandled reset/adaptation events.
- Override registers use value/enable field pairs. Setting an override value without the matching enable, or enabling an override with stale value bits, can create misleading PHY/PCS state.
- RAWLANE blocks are highly repetitive. Copy/paste or generator errors can be hard to detect because RAWLANE1, RAWLANE2, and RAWLANE3 names differ mainly by lane number while masks are often identical.
- Many registers are 16-bit shaped with masks ending in `L`; downstream code must not assume 32-bit-wide field coverage just because C integer constants are used.

## Unresolved Cross-Chunk References

- Lines before 14536 contain the heading and shift definitions for `DPCSSYS_CR0_RAWLANE1_DIG_IRQ_CTL_RESET_RTN_REQ`; only its mask definitions are visible in this chunk.
- Lines before this chunk also contain the earlier RAWLANE1 PCS/FSM definitions that lead into the visible IRQ/PMA/TX/RX/PCS tail.
- Lines after 16961 contain the actual `DPCSSYS_CR0_RAWLANE3_DIG_PMA_XF_LANE_RTUNE_CTL` shift and mask definitions, followed by the rest of RAWLANE3 PMA/TX/RX/PCS definitions and later file content.
- The matching offset header and actual MMIO call sites are outside this chunk, so absolute register addresses and concrete call paths cannot be verified here.
- The hardware source database or generator that produced the field map is not visible, so this chunk cannot independently prove why particular fields are reserved, why masks are identical across lanes, or which consumers rely on each field.
