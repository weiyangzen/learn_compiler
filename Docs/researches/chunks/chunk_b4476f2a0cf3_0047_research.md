# Chunk Research: chunk_b4476f2a0cf3_0047

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 112946-115540

## Scope

This chunk is a generated C preprocessor register-field slice from the AMD DPCS 4.2.3 shift/mask header. It contains only `#define` macros whose names end in `__SHIFT`, grouped under `//<register>` comments. There are no functions, structs, enums, inline helpers, include directives, or executable statements in this range.

The visible window contains 2,079 shift macros across 517 register comment groups. The opening line is the final visible field of `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE`, whose register comment and `VAL` field are immediately before this chunk. The closing lines begin `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3` and stop before that register's final fields.

## APIs And Data Defined

The API surface is preprocessor data for register bitfield packing and extraction. Each macro maps a hardware field name to its starting bit position inside a 16-bit register-like field definition. Consumers combine these `__SHIFT` constants with matching `__MASK` constants elsewhere in the same generated header, with address macros from `dpcs_4_2_3_offset.h`, and with AMD display register update helpers.

Major visible field families include:

- `C20_PHY_CR0_RAWLANEAON3_DIG_*`: lane AON3 TX/RX calibration, DCC, startup calibration/adaptation skip bits, continuous adaptation controls, fast flags, VDAC/IDAC offsets, DFE phase/data/bypass/error offsets, IQ calibration and margining, per-bank DCC/adaptation status, RX override input/output, PMA override, signal detect, and lane input/output status.
- `C20_PHY_CR0_LANEX_DIG_ASIC_*`: generic lane ASIC TX/RX override, ASIC input, ASIC output, lane loopback/mode, reset/invert/data/request/low-power/P-state/rate/width fields, TX equalization, RX CDR/VCO/signal-detect/equalization override fields, and status outputs.
- `C20_PHY_CR0_LANEX_DIG_TX_*`: TX power-state control for P0/P0S/P1/P2, power-up timing, TX control/status, TX DCC controls, TX statistics, TX clock alignment, TX LBERT pattern/control, FIFO control, analog transfer TX overrides/status, and TX analog CREG fields.
- `C20_PHY_CR0_LANEX_DIG_RX_*`: RX power-state control for P0/P0S/P1/P2, RX power-up/control/status, VCO calibration, LBERT, CDR and DPLL fields, adaptation controller configuration/status, slicer and DFE offset fields, SSM state-machine fields, statistics counters/match/control fields, IQ correction controls, and analog transfer RX override/status/CREG fields.
- `C20_PHY_CR0_RAWLANEX_DIG_TX_*`: raw lane TX PCS/FW transfer, IRQ mask/enable/status/clear registers, TX control FSM bits, TX clock/term/power-up/restart-calibration controls, PMA transfer overrides, PLL state fields, RTUNE request/ack fields, and TX request/reset forwarding.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_*`: start of raw lane RX PCS transfer override inputs for reset/request, P-state, low-power detect, data enable, invert, CDR SSC, adaptation/margining, recalibration, and the first visible fields of `RX_PCS_XF_OVRD_IN_3`.

Representative field groups show the expected generated pattern: a comment names the register, followed by one or more `REGISTER__FIELD__SHIFT` definitions with hexadecimal bit positions such as `0x0`, `0x8`, or `0xf`. Many groups include `RESERVED_*__SHIFT` fields to preserve the generated bit layout for unused high bits.

## Control Flow

There is no runtime control flow in this chunk. It influences driver behavior only through compile-time macro expansion.

The typical consuming flow is:

1. `dcn316_resource.c` includes `dpcs/dpcs_4_2_3_offset.h` and `dpcs/dpcs_4_2_3_sh_mask.h`.
2. Register-list macros or resource initialization code refer to symbolic DPCS register and field names.
3. The matching offset header supplies the DPCS register address, while this header supplies field shifts and masks.
4. MMIO helpers use the generated field metadata to assemble, update, or decode register values for link PHY, lane, TX, RX, PMA, PCS, firmware-transfer, calibration, adaptation, and interrupt control paths.

Because these are compile-time constants, a wrong value changes later register programming semantics without adding any visible local branch or call path in this header.

## State And Data Effects

The chunk has no mutable C state and performs no reads or writes. Its constants describe hardware state fields that consumers may read or program.

Visible state domains include TX and RX calibration completion, DCC range/code values, per-bank RX adaptation results, signal-detect controls, CDR/VCO settings, power-state enables for P0/P0S/P1/P2, DFE/equalization taps, IQ correction, statistics counters, LBERT test controls, interrupt mask/status/clear bits, PCS/FW transfer handshakes, PMA PLL state, RTUNE request/ack, margining, and recalibration controls.

The field positions are mostly within a 16-bit layout and often use packed multi-bit fields. Examples include paired low/high threshold fields, `*_OVRD_VAL` plus `*_OVRD_EN` pairs, `*_IRQ` plus `*_IRQ_CLR` pairs, and repeated bank/status fields for banked calibration or adaptation state.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` directly includes this exact header along with `dpcs_4_2_3_offset.h`.
- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h` is the sibling address map for these field definitions.
- Other generated DPCS headers in the same directory (`dpcs_4_2_2_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_0_0_sh_mask.h`, and older variants) provide similar ASIC-specific contracts, but this chunk is for DPCS 4.2.3.
- DCN/DPCS register access depends on AMD display MMIO abstractions and token-pasting register-list macros outside this chunk. This header provides field shifts only; it does not define the register addresses, masks for all visible shifts in this slice, or the access functions.
- The same C20 PHY field names also appear in `dcn_3_2_0_sh_mask.h`, where matching `__MASK` macros are visible near the shift macros. That suggests generated reuse across ASIC header families, but this chunk's authoritative contract remains `dpcs_4_2_3_sh_mask.h`.

## Risks And Invariants

- Exact numeric fidelity is the primary invariant. Changing a shift value can silently write a field into the wrong bit position or decode the wrong hardware status.
- Macro names are API. AMD display code often relies on generated names and token pasting, so renaming a register prefix, field name, or suffix can break compilation even when the numeric value is unchanged.
- Reserved-field macros are not dead decoration. They preserve the generated layout and can be used by validation, debug, or register-table code that expects complete bit coverage.
- Repeated banks and repeated P-state blocks are easy to corrupt by copy/paste. Bank 0/1/2/3 calibration/adaptation groups, TX/RX P0/P0S/P1/P2 power-state groups, and DFE tap groups must keep their instance-specific names.
- `*_OVRD_VAL` and `*_OVRD_EN` fields are semantically paired. Misaligning only one member can force or fail to force hardware state during PHY bring-up, training, margining, or debug flows.
- IRQ status and clear fields must retain their separate names and bit positions. Confusing `*_IRQ`, `*_IRQ_CLR`, masks, and enable flags can cause stuck, masked, or spuriously acknowledged lane events.
- This chunk cannot be validated as a standalone header fragment because it begins and ends inside larger generated context and contains no include guard boundaries.

## Unresolved Cross-Chunk References

- The register comment and `VAL` field for `C20_PHY_CR0_RAWLANEAON3_DIG_TX_CAL_DONE` are immediately before this chunk at lines 112944-112945; this chunk only includes its `RESERVED_15_1` shift.
- `C20_PHY_CR0_RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_3` continues after the requested range with `LOOPBACK_SEL`, `LOOPBACK_SEL_OVRD_EN`, and `RESERVED_15_15` shifts at lines 115541-115543, followed by `RAWLANEX_DIG_RX_PCS_XF_OVRD_IN_4`.
- The matching `__MASK` definitions for the visible `__SHIFT` macros are outside this requested line range, either earlier/later in the same generated header or in closely related generated headers. This chunk alone cannot verify field widths.
- The offset/address definitions for these registers are outside the chunk in `dpcs_4_2_3_offset.h`.
- The actual driver code that reads or writes these fields is outside this header, primarily through DCN 3.1.6 resource setup and shared AMD display PHY/register helper code.
- The generation source for the ASIC register database is not visible, so the reason for each reserved range, repeated bank, or cross-header duplicate cannot be proven from this chunk alone.
