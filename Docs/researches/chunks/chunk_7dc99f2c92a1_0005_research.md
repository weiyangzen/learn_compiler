# Chunk Research: chunk_7dc99f2c92a1_0005

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 9724-12196

## Scope

This chunk is a generated-style AMD DPCS 3.1.4 shift/mask header slice. It contains only preprocessor constants for hardware register bit fields: `__SHIFT` values and matching `_MASK` values grouped under `//DPCSSYS_...` register comments.

The requested range starts in the middle of `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1`, covers the tail of RAWLANE2 PCS transfer fields, a large complete RAWLANE3 digital/PCS/FSM/IRQ/PMA/TX/RX section, complete RAWAONLANE0 and RAWAONLANE1 always-on lane sections, most of RAWAONLANE2, and ends inside `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`.

The slice has 2,473 lines: 2,112 `#define` lines and 361 register-group comments. It defines no functions, structs, enums, storage objects, include directives, or conditionals.

## APIs And Data Defined

The effective API is a macro namespace consumed by AMD display register helpers. Each field normally appears as:

- `DPCSSYS_...__FIELD__SHIFT`: the least-significant bit position.
- `DPCSSYS_...__FIELD_MASK`: the bit mask for the field.

Major visible register families:

- RAWLANE2 PCS tail: transmit ATE override field tail, master MPLL loop enables, RX ATE override fields, RX override output, and secondary TX override fields.
- RAWLANE3 PCS transfer registers: TX/RX override inputs and outputs, TX/RX PCS input/output state mirrors, adaptation status and figure-of-merit fields, lane number, reserved placeholders, ATE override inputs, RX EQ override, TX/RX termination controls, and RX phase-2 calibration fields.
- RAWLANE3 FSM and interrupt control: FSM override/status/monitor fields, fast RX/TX calibration flags, common-calibration MPLL/RCAL status, lock/OCLA/debug fields, TX DCC flags/status, IRQ status, IRQ clear, and IRQ mask fields for reset, request, rate, pstate, adapt, lane mode, phase-2 calibration, serial loopback, DCC on-demand, and TX reset/request events.
- RAWLANE3 PMA transfer layer: lane/supervisor/MPHY override input/output fields, PMA TX/RX input and output fields, lane rtune control, and RX adapt override output.
- RAWLANE3 TX/RX control: TX FSM and clock control, DCC continuous status, TX/RX OCLA fields, RX FSM control, RX loss-of-signal mask count, RX data-enable override, off-cancel/adapt continuous status, and UPCS OCLA fields.
- RAWAONLANE0, RAWAONLANE1, and RAWAONLANE2 always-on lane fields: analog front-end adaptation offsets, DFE reference and data/bypass/error offsets, RX phase adjust, MPLLA/MPLLB coarse tune and disable fields, init power-up status, adaptation controls, fast calibration flags, common calibration status, TX/RX disable overrides, loss-of-signal and signal-detect controls, RX PMA status/overrides, signal-detect calibration codes, VREF generator enable, DCC calibration codes, TX DCC bank/control fields, MPLL bandgap control, signal-detect output overrides, firmware config flags, lane transceiver-mode overrides, RX signal-detect config, and TX DCC config.

Representative field semantics visible from names include reset/request handshakes, power state/rate/width selection, MPLL A/B selection and enable, loopback enables, TX async/data/beacon overrides, RX validity/adaptation/loss-of-signal controls, VCO/ref load overrides, equalization and DFE calibration codes, signal-detect filtering, IRQ status/clear/mask bits, PMA termination and squelch controls, and DCC calibration code storage.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect:

- Driver code includes this header with the matching DPCS offset header and register accessor macros.
- Consumers select an indexed DPCS register such as `ixDPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN` from `dpcs_3_1_4_offset.h`, then combine the shift/mask constants in this file to extract or update a field.
- Register helper macros outside this file perform read/modify/write, polling, interrupt acknowledgement, and hardware sequencing.
- The order of groups is generated in hardware address order: RAWLANE2 tail, RAWLANE3 logical register blocks, then RAWAONLANE0/1/2 repeated always-on lane blocks.

The field definitions encode layout only; they do not specify programming order, reset values, valid enumerations, timing constraints, or side effects.

## State And Invariants

The macros are compile-time constants and mutate no state. They describe the bit-level state layout of DPCS indexed hardware registers.

Important invariants visible in the chunk:

- Field pairs must stay consistent: each `__SHIFT` should match the low bit of its corresponding `_MASK`.
- Most fields are 16-bit register fields with masks ending in `L`, commonly using `0x0001L` through `0x8000L` and reserved masks filling unused upper bits.
- RAWLANE3 repeats patterns already visible for RAWLANE2 fields, but with lane-specific macro prefixes and sometimes different field coverage. Renaming or deduplicating by apparent equality would break token-based consumers.
- RAWAONLANE0, RAWAONLANE1, and RAWAONLANE2 largely repeat the same always-on lane register layout. The lane number is part of the macro name, while many shifts and masks are identical across lanes.
- IRQ clear groups mirror IRQ status groups, and IRQ mask groups aggregate many of the same event names. These must remain aligned for interrupt code to clear and mask the intended event bits.
- RX/TX override fields frequently use value/enable pairs, such as `*_OVRD_VAL` with `*_OVRD_EN`. Setting only one side has different hardware meaning than setting both.
- Reserved fields are explicitly defined and often cover all unused bits. Consumers should avoid treating reserved masks as writable feature bits.
- DCC calibration code registers use 10-bit code masks such as `0x03FFL` with `RESERVED_15_10_MASK`; this pattern repeats across I/Q, common/differential, and bank 0/1 code registers.

## Dependencies

Direct preprocessor dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` supplies the indexed register addresses, including visible companions such as `ixDPCSSYS_CR0_RAWLANE3_DIG_PCS_XF_TX_OVRD_IN`, `ixDPCSSYS_CR0_RAWAONLANE0_DIG_FAST_FLAGS`, and `ixDPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1`.
- AMD display register helper macros outside this file depend on exact macro spelling and suffix conventions to concatenate register and field names.
- Adjacent DPCS versions, such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, contain parallel definitions that may be used for cross-version comparison but are not dependencies of this file.

Hardware dependencies inferred from the macro names include DPCS raw lanes, always-on lane calibration logic, PCS/PMA transfer interfaces, MPLL A/B control, RX adaptation and DFE calibration, TX/RX DCC calibration, signal-detect/loss-of-signal logic, and interrupt control for per-lane events.

## Risks

- This header is almost certainly generated from hardware register specifications. Manual edits can compile cleanly while corrupting MMIO bit operations at runtime.
- Chunk-boundary risk is high at both ends: the first visible lines are not the start of their register group, and the final register group continues after line 12196.
- Similar repeated lane blocks make copy/paste mistakes difficult to see. A RAWAONLANE0 constant with a RAWAONLANE1 name, or a RAWLANE3 field copied from RAWLANE2 without checking the offset header, could silently target the wrong lane.
- Shift/mask mismatches are behaviorally serious because common helpers rely on shifting values into the mask. An incorrect shift can leak writes into reserved or unrelated control bits.
- Value/enable override pairs are easy to misuse in consumers. The mask names show many controls where an override value is inert unless the corresponding override enable bit is set.
- IRQ status, clear, and mask fields have similar names but different side effects in hardware. Confusing them in consumers can lose interrupts or leave events stuck asserted.
- Reserved masks are present throughout. Treating them as ordinary writable bits risks undocumented hardware behavior.
- Calibration and adaptation fields affect PHY behavior. Bad values in VCO/ref load, RX EQ, DFE, DCC, signal-detect, or MPLL controls can plausibly destabilize link training or lane bring-up.
- The `_MASK` suffix and `__SHIFT` double-underscore convention are part of a token-concatenation API; even cosmetic renames can break builds or register tables.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR0_RAWLANE2_DIG_PCS_XF_ATE_TX_OVRD_IN_1` begins before line 9724. The visible range starts after its first `DETRX_REQ` shift definitions and only includes the rest of that group.
- Earlier RAWLANE2 PCS, PMA, FSM, IRQ, TX/RX, and always-on lane definitions are outside this chunk.
- `DPCSSYS_CR0_RAWAONLANE2_DIG_RX_DCC_CAL_ICM_CODE_1` continues after line 12196 with its mask definitions, and subsequent RAWAONLANE2 DCC code/config registers are also outside this chunk.
- The matching register offsets are not in this chunk; they must be read from `dpcs_3_1_4_offset.h` to map any field group to an indexed register address.
- Register accessor macros and all runtime users are outside this header, so this chunk alone cannot establish which fields are actually read, written, polled, or left unused.
- Reset values, valid enumerated values, timing requirements, and side-effect rules are not encoded in this header and would require hardware documentation or consumer-code analysis.
