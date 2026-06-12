# Chunk Research: chunk_5b516615ae61_0077

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 185583-188022

## Scope

This chunk is a middle slice of the generated DCN 3.2.0 register shift/mask header. It defines C preprocessor constants for C20 PHY CR3 register bitfields. The content is data-only: every visible API is a `#define` for a field shift or field mask, with comment anchors naming the hardware register.

The requested range contains 2,120 visible `#define` lines and 320 register comment anchors. It starts inside `C20_PHY_CR3_LANEX_DIG_ANA_XF_RX_DAC_CTRL_SEL`, at the final `RESERVED_15_6_MASK`, then covers complete RX analog, raw-lane TX/RX PCS/FW/IRQ/control/PMA, raw-lane FSM, and raw-lane-always-on TX firmware/calibration groups. It ends inside `C20_PHY_CR3_RAWLANEAONX_DIG_TX_DCC_CTRL_RANGE_CODE`, after only `TX_DCC_CTRL_RANGE__SHIFT`; the remaining fields for that register continue after this chunk.

## APIs And Data Defined

- The public surface is macro constants named `C20_PHY_CR3_<register>__<field>__SHIFT` and `C20_PHY_CR3_<register>__<field>_MASK`.
- Shift macros encode the low bit position of each hardware field, usually within a 16-bit register word.
- Mask macros encode the bitmask for that field, with values such as `0x0001L`, `0x00FFL`, `0xFF00L`, or reserved masks such as `0xFFFCL`.
- Register comment anchors delimit each generated field group. They are not APIs themselves, but they preserve the mapping between the generated macros and hardware register names.

Major visible register families include:

- `LANEX_DIG_ANA_XF_RX_*`: RX analog controls and status for DCC calibration DAC range, AFE override input fields, scope controls, slicer controls, IQ/IQC bypass/data controls, calibration DAC enable, loopback control, sample selectors, termination-code override, `STAT_OUT_*`, `STAT_IN_0`, and analog control registers `RX_ANA_CREG00` through `RX_ANA_CREG11`.
- `RAWLANEX_DIG_TX_PCS_XF_*`: TX PCS lane override/input/output and context configuration fields, including reset requests, rate requests, power-state fields, data enables, polarity/inversion, rate, training, and context configuration values.
- `RAWLANEX_DIG_TX_FW_XF_*`: TX firmware-facing override, input, output, lane-number, power, reset, PLL, electrical idle, and mode fields.
- `RAWLANEX_DIG_TX_IRQ_CTL_*`: TX IRQ mask, enabled flags, event status bits, and clear registers for rate, reset, request, RX-to-TX parallel loopback enable/disable, retune, termination control, and lane transceiver mode events.
- `RAWLANEX_DIG_TX_CTL_*` and `RAWLANEX_DIG_TX_PMA_XF_*`: TX control FSM, clock, off-canvas continuous status, rate IRQ acknowledgement, termination code, firmware power-up done, MPLLA/MPLLB restart calibration controls, PMA override/input/output, and retune controls.
- `RAWLANEX_DIG_RX_PCS_XF_*`: RX PCS override/input/output and context configuration fields, including reset, request, p-state/rate, adaptive controls, lane enable, polarity, symbol lock, bitlock, deskew, margining, and context configuration.
- `RAWLANEX_DIG_RX_FW_XF_*`: RX firmware-facing override/input/output, adaptation acknowledgement/FOM, TX pre/main/post direction hints, clock control, request/rate/p-state/reset, adaptation mode, and margining fields.
- `RAWLANEX_DIG_RX_IRQ_CTL_*`: RX IRQ mask, enabled flags, status bits, and clear fields for reset, request, rate, p-state, adaptation request/disable, termination control, and margining lifecycle events.
- `RAWLANEX_DIG_RX_CTL_*` and `RAWLANEX_DIG_RX_PMA_XF_*`: RX termination, off-canvas/adaptation status, adaptation mode/select, ppm drift, CDR detector status, PMA misc controls, adaptation override enables, FOMs, reference error fields, IQ left/right, phase-adjust linear/map controls, margin deltas/status/error, FSM control, rate IRQ ack, IQ code read/write, and PMA crossing fields.
- `RAWLANEX_DIG_FSM_*`: FSM override/jump/control, memory breakpoints, address/status monitors, firmware config stage, scratch registers, CR lock, fast-path flags, skip flags for TX/RX DCC, AFE, DFE, IQ, phase, VCO, signal detect, vgen, margining, and RX calibration status.
- `RAWLANEAONX_DIG_TX_*`: always-on TX firmware states, SRAM recorder controls, CCA counters, startup/continuous algorithm controls, fast flags, high-power protection override/input, lane transceiver mode override/input, init power-up done, generic override input, MPLLA/MPLLB DCC bank range/code fields, and per-bank and aggregate calibration-done status.

## Control Flow

There is no C runtime control flow in this chunk. The macros are compile-time constants consumed by register access code elsewhere.

The implicit control flow is hardware-facing:

1. Driver code includes this `*_sh_mask.h` file with the matching offset header.
2. Register-table macros or field-update helpers paste register and field names into `__SHIFT` and `_MASK` constants.
3. MMIO helpers read, modify, and write the target register using the mask and shift to isolate or set a field.
4. The hardware PHY FSM, firmware interface, IRQ latch/clear logic, calibration engines, and analog RX/TX datapaths react to those programmed bits.

Fields named `*_OVRD_EN`, `*_CLR`, `*_ACK`, `*_REQ`, `*_DONE`, `FAST_*`, and `SKIP_*` encode control-flow edges in the hardware or embedded PHY firmware, even though this header itself does not branch.

## State And Data Effects

- The header has no mutable software state and performs no reads or writes.
- Consumers use these constants to modify hardware state in C20 PHY CR3 lane and always-on TX registers.
- RX analog state covered here includes AFE attenuation/VGA/rate/CTLE/bias/VCM overrides, DCC calibration DAC range, slicer controls, loopback, IQ/IQC bypass/data controls, termination-code output, sample selection, CREG analog parameters, and status readback fields.
- TX lane state covered here includes PCS lane requests, rate/p-state programming, power/reset coordination, firmware inputs/outputs, IRQ status and clears, PMA retune, termination code, PLL restart calibration, high-power protection, lane transceiver mode, and DCC calibration bank data.
- RX lane state covered here includes adaptation controls, p-state/rate/reset requests, margining events and status, IQ/phase adjustment, CDR status, PMA mode, termination, IRQs, and firmware exchange fields.
- FSM state covered here includes firmware scratch/config registers, breakpoint/monitor controls, fast-mode flags, skip-calibration controls, and RX calibration status.

## Dependencies

- This chunk depends on the rest of `dcn_3_2_0_sh_mask.h` for adjacent field definitions, the include guard, and neighboring C20 PHY register families.
- It pairs with `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_offset.h`, which supplies register offsets for the same symbolic register names. This chunk supplies only bit positions and masks.
- Consumers are AMDGPU DCN/DC PHY, link, register-table, and MMIO update code that can construct field references from generated macro names.
- The macros assume the standard AMD generated-register convention: each field generally has a `__SHIFT` constant and a `_MASK` constant, and reserved fields are represented explicitly.
- Hardware behavior depends on the C20 PHY CR3 register specification and PHY firmware contract; that authoritative source is not present in this repository slice.

## Risks And Invariants

- Exact macro names are an ABI-like compile-time contract for token-pasting register helpers. Renaming, changing suffix order, or dropping a field can break builds or silently select the wrong bitfield.
- Numeric mask/shift values must match the hardware register map exactly. A one-bit error can redirect an override, clear the wrong IRQ, skip an unintended calibration, or misreport status.
- Reserved fields are still defined and occupy bit ranges. Consumers should avoid programming reserved bits unless generated driver code explicitly requires a preserved mask/update pattern.
- Several registers use paired status and clear forms, for example `*_IRQ` and `*_IRQ_CLR`. Confusing the two can leave interrupts latched or accidentally acknowledge events.
- Many override controls use a value bit plus an enable bit. Programming the value without the associated `*_OVRD_EN` field may have no hardware effect; setting the enable without a valid value can force unintended PHY behavior.
- `FAST_*` and `SKIP_*` FSM fields alter calibration/adaptation sequencing. Their masks are compile-time data here, but consumers can materially change PHY bring-up behavior through them.
- Repeated banked DCC/calibration registers for MPLLA/MPLLB banks 0-3 must remain consistent. A copy/paste error between bank number, A/B PLL selector, full/half field, or done flag would compile but target the wrong calibration state.
- Chunk-local completeness checks must account for boundary splits: the first and last visible registers are incomplete due to the requested line range.

## Unresolved Cross-Chunk References

- Lines before 185583 contain the register anchor and earlier fields for `C20_PHY_CR3_LANEX_DIG_ANA_XF_RX_DAC_CTRL_SEL`; this chunk only includes its `RESERVED_15_6_MASK`.
- Lines after 188022 contain the rest of `C20_PHY_CR3_RAWLANEAONX_DIG_TX_DCC_CTRL_RANGE_CODE`, including `RESERVED_15_4__SHIFT`, `TX_DCC_CTRL_RANGE_MASK`, and `RESERVED_15_4_MASK`, plus later TX DCC code and bank-selection registers.
- The matching offset definitions are outside this chunk, so absolute MMIO addresses and base indexes cannot be resolved here.
- The C code paths that read or write these fields are outside the requested range; this chunk alone cannot identify which fields are actively used by the current driver.
- The PHY firmware and hardware register specification are not visible here, so field semantics are inferred from generated names only.
