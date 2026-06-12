# Chunk Research: chunk_d7f5930b0ba3_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_sh_mask.h`
Line range: 23905-26296

## Scope

This chunk is a middle slice of the generated DPCS 4.2.2 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements appear in the requested range.

The range starts mid-register with the remaining mask definitions for `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1`, continues through CR0 lane analog RX ATB fields, raw memory data fields, raw lane PCS/PMA/FSM/IRQ/TX/RX control fields, and then crosses into the `dpcssys_cr1_rdpcstxcrind` address block. The CR1 portion covers supervisor digital and analog fields for reference clocks, MPLLA/MPLLB overrides, spread-spectrum controls, bandgap/prescaler/RTUNE, power-control timers, and the start of analog MPLL override-output fields. The chunk ends partway through `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`.

## APIs And Data Defined

- The public surface is a set of generated `#define` constants named like `DPCSSYS_<register>__<field>__SHIFT` and `DPCSSYS_<register>__<field>_MASK`.
- The chunk contains 2,123 visible `#define` directives: 1,064 `__SHIFT` macros and 1,059 `_MASK` macros. The count mismatch is expected because the requested range begins after several `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1` shift definitions and ends before the mask definitions for `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`.
- `__SHIFT` macros provide bit positions, usually in the low 16 bits of indirect DPCS registers. `_MASK` macros provide the corresponding bit masks, commonly full-width `0x0000FFFFL`, byte-sized masks such as `0x000000FFL`, nibble fields, single-bit control flags, and explicit reserved ranges.
- This header is the field-definition companion to `dpcs_4_2_2_offset.h`, where the same register names are defined as `ixDPCSSYS_*` indirect register addresses. For example, this chunk's `DPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN__*` fields pair with `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN`, and the CR1 RTUNE fields pair with `ixDPCSSYS_CR1_SUP_DIG_RTUNE_*`.

Major visible field families include:

- CR0 analog RX ATB measurement/force fields: `ANA_RX_ATB_MEAS2` through `MEAS4`, `ANA_RX_ATB_FRC`, and `ANA_RX_RESERVED1`, plus trailing masks for `ANA_RX_ATB_MEAS1`.
- CR0 raw memory fields: ROM/RAM `DATA` fields for common block bank 0 row 0.
- CR0 raw lane PCS transfer fields: TX/RX override inputs and PCS inputs/outputs, reset/request/pstate/rate/width controls, MPLL selection/enables, detect-RX request/result, loopback, data enable, adaptation controls, equalization override, termination, ATE override, lane number, and reserved fields.
- CR0 raw lane FSM and fast-calibration fields: override controls, memory/status monitors, startup/adaptation/AFE/DFE/bypass/reference/IQ/continuous calibration flags, common calibration status, CR lock, DCC flags/status, OCLA, TX EQ update, RCAL status, and RX IQ phase offset.
- CR0 IRQ control fields: reset/request/rate/pstate/adaptation IRQ latches and clears, lane transceiver-mode IRQs, phase-2 calibration IRQs, loopback IRQs, DCC on-demand IRQ, TX IRQs, and IRQ mask fields.
- CR0 PMA and lane digital controls: PMA lane/supervisor/TX/RX override and ASIC input/output fields, MPHY overrides, RX adaptation override outputs, TX/RX FSM controls, clock controls, data-enable/LOS controls, and status/OCLA fields.
- CR1 supervisor digital fields: ID code, reference-clock and MPLL clock overrides, MPLLA/MPLLB override inputs, SSC peak/stepsize fields, charge-pump controls, supervisor and level overrides, debug, ASIC input mirrors, and clock/divider input mirrors.
- CR1 supervisor analog fields: prescaler, RTUNE, bandgap, switch power measurement, MPLLA/MPLLB analog misc/override/ATB/control/reserved fields, MPLL power-control override/status/timer/calibration fields, SSC spread type, clock/reset power-up timers, RTUNE status/set/config counters, and analog MPLLA/MPLLB override outputs.

## Control Flow

There is no runtime control flow in this chunk. Consumers use the macros during compilation to form register bitfield operations against DPCS indirect registers.

The typical consuming flow is:

1. A DCN 3.1.5 source file includes `dpcs_4_2_2_offset.h` and `dpcs_4_2_2_sh_mask.h`.
2. Register-table or access macros select an `ixDPCSSYS_*` offset from the offset header and field `__SHIFT`/`_MASK` values from this header.
3. MMIO or indirect-register helpers read, modify, and write the target register using the mask to clear or isolate the field and the shift to pack or unpack the field value.
4. Hardware behavior changes in the DPCS PHY/PCS/PMA/supervisor block, not in this header.

Because the macros are consumed by token pasting and register helper conventions, control-flow impact is indirect: a wrong shift or mask can make otherwise valid driver code program the wrong bits during link bring-up, PHY calibration, PLL programming, interrupt setup, test/ATE override, or status polling.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- Its constants describe hardware bit layout for DPCS CR0 lane and CR1 supervisor registers.
- Consumer-visible hardware state includes RX/TX reset and request handshakes, power states, lane widths/rates, MPLL selection and state, clock enables, analog test bus measurement paths, RX adaptation and equalization controls, termination/RTUNE settings, IRQ masks/latches, fast-calibration state machines, PLL/SSC/prescaler/bandgap controls, and analog override outputs.
- Reserved and `NC` masks are part of the state contract. Consumers must preserve those bits unless the hardware programming guide explicitly says otherwise.
- Many fields are override/value pairs, such as `*_OVRD_VAL` plus `*_OVRD_EN`; correct state programming usually requires value and enable fields to be updated consistently.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn315/dcn315_resource.c` directly includes both `dpcs/dpcs_4_2_2_offset.h` and this mask header for DCN 3.1.5 resource/register definitions.
- The companion offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_2_offset.h`; it supplies `ixDPCSSYS_*` register addresses such as `ixDPCSSYS_CR0_RAWLANEX_DIG_PCS_XF_TX_OVRD_IN` and `ixDPCSSYS_CR1_SUP_DIG_RTUNE_CONFIG`.
- DPCS base segment definitions are visible near the include site in `dcn315_resource.c` as `DPCS_BASE__INST0_SEG*`; this chunk supplies field positions only, not base addresses.
- The broader AMD display register-helper stack supplies the actual read/write/update behavior. This generated header depends on those helpers preserving the convention that `__SHIFT` and `_MASK` names match a register and field token exactly.
- Neighbor generated DPCS headers such as `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_3_sh_mask.h`, and `dpcs_3_1_4_sh_mask.h` define related ASIC variants, but this file is the specific DPCS 4.2.2 field contract used by the DCN 3.1.5 path.

## Risks And Invariants

- Numeric fidelity is the main invariant. A one-bit shift or mask error can silently corrupt a neighboring hardware field while the driver still compiles.
- Shift/mask pairs must stay aligned by register and field name. This chunk deliberately violates local pairing at its boundaries: it begins with masks whose shifts are above line 23905, and it ends with shifts whose masks are below line 26296.
- The register prefix encodes hardware topology. Confusing `CR0_RAWLANEX` lane fields with `CR1_SUP` supervisor fields, or MPLLA fields with MPLLB fields, can compile if token names are changed in several places but target the wrong control path.
- Override fields are especially risky because many require a value bitfield and a separate enable bit. Setting only one side can leave stale hardware state or make an override appear ineffective.
- Status, IRQ latch, and IRQ clear fields have different semantics despite similar names. Treating `*_IRQ`, `*_IRQ_CLR`, and `*_IRQ_MASK` as interchangeable would be a behavioral bug in consumers.
- Reserved and `NC` fields should not be repurposed by hand edits. Generated reserved masks document occupied bit positions that access helpers should normally preserve.
- The file is generated and very broad. Manual edits are high risk unless they are traceable to the authoritative ASIC register database or a documented hardware workaround.

## Unresolved Cross-Chunk References

- Lines before 23905 contain the comment and shift definitions for `DPCSSYS_CR0_LANEX_ANA_RX_ATB_MEAS1`, plus the `master_atb_en` mask at line 23904. This chunk only sees the remaining masks for that register.
- Lines after 26296 contain the rest of `DPCSSYS_CR1_SUP_DIG_ANA_MPLLB_OVRD_OUT_0`, including the remaining shifts and all corresponding masks, followed by additional CR1 supervisor/lane definitions and the eventual end of the generated header.
- Field macros in this chunk cannot identify absolute register addresses without `dpcs_4_2_2_offset.h` and the DPCS base definitions used by consumers.
- Runtime users of many individual fields are not visible in this chunk. The requested range documents the register contract; the link-training, PHY, PLL, calibration, IRQ, and debug flows that decide when to touch these fields live outside the header.
- The generator source or hardware register database is not present here, so the reason for specific reserved gaps, field widths, and ASIC-variant differences remains external.
