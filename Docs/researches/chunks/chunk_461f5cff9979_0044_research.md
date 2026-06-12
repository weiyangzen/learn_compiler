# Chunk Research: chunk_461f5cff9979_0044

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 105170-107636

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 shift/mask header. It defines C preprocessor constants for 16-bit bitfields in C20 PHY CR1 raw-lane digital TX/RX, IRQ, PMA, PCS, firmware-interface, and FSM/control registers.

The range is data-only header content. It contains no functions, structs, enums, branches, loops, or storage definitions. The visible content consists of 2,097 `#define` lines and 370 register-section comments. Of those defines, 1,047 are `__SHIFT` constants and 1,050 are `*_MASK` constants. The mismatch is caused by chunk-boundary cuts: the range starts inside RAWLANE0 RX IRQ mask definitions and ends inside RAWLANE2 TX PCS override mask definitions.

## APIs And Data Defined

- The public API surface is generated macro names shaped as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- Register groups are commented with `//C20_PHY_CR1_RAWLANE...` markers, then each field gets a shift value and a bit mask. The masks are mostly 16-bit literals with an `L` suffix, such as `0x0001L`, `0x00FFL`, `0x3FFFL`, `0xFC00L`, and `0xFFFFL`.
- The beginning of the chunk completes part of `C20_PHY_CR1_RAWLANE0_DIG_RX_IRQ_CTL_IRQ_MASK`, including RX request/rate/pstate/adapt/reset/termination/margin interrupt mask bits.
- RAWLANE0 RX IRQ/control coverage includes IRQ enable flags, per-event IRQ status bits, per-event clear bits, termination code, off-cancellation/adaptation status, adaptation mode/select, PPM drift, CDR detection, PMA miscellaneous controls, adaptation FOM/error/IQ/phase/margin fields, RX FSM IRQ enables, rate IRQ acknowledge, IQ/phase update fields, and RX PMA handshake overrides.
- RAWLANE0 FSM coverage includes override/jump/breakpoint/status/configuration registers, scratch registers `FW_SCRATCH_0` through `FW_SCRATCH_11`, CR register/memory lock bits, fast-mode bits, many TX/RX calibration skip bits, and RX calibration status.
- RAWLANE1 coverage is much larger and starts at the TX side. It includes TX PCS lane override/input registers, TX PCS firmware override/input/output/context configuration registers, TX firmware interface registers, TX IRQ mask/enable/status/clear registers, TX FSM/clock/termination/power-up/MPLL calibration controls, TX PMA lane/supervisor/RTUNE controls, then RX PCS/FW/IRQ/control/PMA/FSM groups with the same broad shape as RAWLANE0.
- The chunk ends after the start of RAWLANE2 TX PCS fields: lane override, lane input, `TX_PCS_XF_OVRD_IN_0`, all of `TX_PCS_XF_OVRD_IN_1`, and the opening part of `TX_PCS_XF_OVRD_IN_2`.

## Control Flow

There is no runtime control flow in this chunk. These macros participate in compile-time construction of register field operations elsewhere in the AMDGPU display driver.

The typical consuming flow is:

1. DCN 3.2.0 code includes `dcn_3_2_0_sh_mask.h` together with the matching offset header.
2. Register table macros or hand-written code select a register and field by token-pasting the generated names.
3. MMIO helpers use the `__SHIFT` and `_MASK` constants to extract, clear, set, or test fields in a 16-bit register value.
4. Hardware state changes occur only in the consuming code that writes registers; this header supplies the bit positions and masks.

Incorrect constants here can redirect later driver logic even though this file has no executable statements. For example, a wrong IRQ mask bit can leave PHY events unmasked or hidden, and a wrong override-enable mask can make firmware or software drive a lane-control signal unexpectedly.

## State And Data Effects

- This chunk has no mutable C state and performs no reads or writes.
- The constants describe hardware state layout for C20 PHY CR1 raw lanes. Consumers can affect TX/RX reset/request handshakes, lane power state, low-power detect, rate selection, PLL/MPLL state, lane skew, loopback, beacon/data/invert signals, clock readiness, termination control, RTUNE, adaptation flow, RX margining, DCC/DFE/AFE/VGA/CTLE calibration skipping, CDR tracking, and calibration status.
- IRQ state is represented as mask, enable, status, clear, and acknowledge fields. The visible IRQ domains include TX rate/request/reset/parallel loopback/RTUNE/term/xcvr-mode events and RX request/rate/pstate/adapt/reset/term/margin events.
- Firmware-interface state is represented by `*_FW_XF_*` registers that expose reset/request/ack, lane number, adaptation acknowledgement/FOM, TX pre/main/post direction, clock control, and override-enable bits.
- FSM state is represented by jump address/bank, command start, override enable, breakpoints, status monitor bits, configuration stage bits, scratch values, lock bits, fast-path toggles, and numerous calibration skip toggles.
- Reserved fields are explicitly defined with masks. Consumers should preserve them unless the hardware programming sequence intentionally writes the full register value.

## Dependencies

- The matching offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h` provides the corresponding `ixC20_PHY_CR1_RAWLANE*` register indices used with these field masks. Nearby offset definitions show RAWLANE0-3 TX/RX IRQ control register indices and raw-lane instance spacing.
- DCN 3.2.0 display code includes this header from files such as `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn32/irq_service_dcn32.c`, `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn32/dcn32_resource.c`, GPIO translation/factory files, the DCN 3.2 clock manager, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gmc_v11_0.c`.
- Register field consumers depend on AMDGPU/DC register helper macros that combine offset constants with these masks and shifts for read-modify-write operations. The helper definitions are outside this chunk.
- Closely related generated DPCS headers, for example `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`, contain analogous `C20_PHY_CR1_RAWLANE*` field layouts. Those files can help compare generated field shapes but are not authoritative for this DCN 3.2.0 header.

## Risks And Invariants

- The main invariant is bitfield fidelity to the ASIC register database. Any hand edit to a shift or mask can silently corrupt MMIO field access.
- Every visible non-reserved field normally needs a matching `__SHIFT` and `_MASK` macro. Boundary cuts in this chunk make this unsafe to validate locally for the first and last register groups.
- Field masks must match shifts and widths. Common patterns include single-bit fields at `0x0001L << shift`, 2-bit pstate/mode fields such as `0x0003L`, 3-bit or 4-bit mode/rate/link fields, 8-bit value fields such as `0x00FFL`, 10-bit margin/termination values such as `0x03FFL`, and full 16-bit scratch/memory-address fields.
- RAWLANE instance names are part of the macro API. Copying RAWLANE0 fields into RAWLANE1 or RAWLANE2 names, or changing suffix order, would compile only if no consumer references the old token-pasted name.
- IRQ status and clear fields often have similar names but distinct suffixes. Mixing `*_IRQ`, `*_IRQ_CLR`, `*_ACK`, `*_MSK`, and `*_EN` fields would change interrupt semantics.
- Override registers pair value bits with override-enable bits. Setting a value bit without the corresponding enable bit, or vice versa, can produce misleading software expectations during PHY bring-up/debug.
- Calibration skip and fast-mode fields are high-risk because they can bypass hardware initialization/adaptation paths. The names in this range indicate TX DCC, RX AFE/DFE/IQ/DCC/VGA/CTLE/ATT/margining and related startup/rate/continuous calibration controls.
- Reserved masks are explicit. Generic register writers must avoid destroying reserved bits unless the generated programming sequence requires a whole-register write.
- Since this is generated content, formatting and naming regularity are significant. Token-pasting macros elsewhere may depend on exact prefixes like `C20_PHY_CR1_RAWLANE1_DIG_RX_CTL_...`.

## Unresolved Cross-Chunk References

- Lines before 105170 contain the start of `C20_PHY_CR1_RAWLANE0_DIG_RX_IRQ_CTL_IRQ_MASK`, including its comment and early `__SHIFT` definitions. This chunk begins at `RX_MARGIN_VDAC_START_IRQ_MSK__SHIFT`, so the full field list for that register is cross-chunk.
- Lines after 107636 contain the remainder of `C20_PHY_CR1_RAWLANE2_DIG_TX_PCS_XF_OVRD_IN_2`, including masks after `MASTER_MPLLA_STATE_OVRD_EN_MASK`, and the rest of RAWLANE2 plus later lane/register families.
- The matching register offsets and base/indexing rules are outside this chunk in `dcn_3_2_0_offset.h`; this chunk alone cannot resolve absolute MMIO addresses.
- The C helper macros that use these field definitions, and the specific call sites that program C20 PHY CR1 raw lanes, are outside this chunk.
- The hardware register database or generator that produced this file is not present in the chunk, so intentional gaps, reserved fields, and lane-to-lane differences cannot be independently verified here.
