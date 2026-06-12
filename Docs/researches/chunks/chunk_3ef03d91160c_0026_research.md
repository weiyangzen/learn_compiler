# Chunk Research: chunk_3ef03d91160c_0026

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 60826-63253

## Scope

This chunk is a generated AMD DPCS 4.2.3 register shift/mask header slice. It contains only preprocessor constants: no C functions, data structures, or executable statements. The visible API is a large set of `#define` names that encode bit positions (`__SHIFT`) and bit masks (`_MASK`) for DPCS hardware registers.

The line range starts inside `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` and ends inside `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS`, so both boundary register groups are incomplete in this chunk.

## APIs

- CR2 raw lane interrupt-control macros cover interrupt mask/status/clear fields for RX request/rate/pstate/adapt/reset, lane transceiver mode, phase-2 calibration, RX-to-TX serial loopback, DCC on-demand, TX reset, and TX request. These expose one-bit interrupt status, clear, and mask fields plus reserved ranges.
- CR2 raw lane PMA/PCS crossbar macros expose lane/supervisor/TX/RX override inputs and outputs, PMA acknowledgements, MPHY overrides, RX adaptation override, TX/RX FSM control/status, OCLA/UPCS observation controls, ATE RX/TX override inputs, master MPLL loop selection, and PCS TX/RX override outputs.
- A new address block begins at line 61283: `dpcssys_cr3_rdpcstxcrind`. Within this block, CR3 supervisor digital macros expose ID code fields, reference clock overrides, MPLLA/MPLLB divider and HDMI clock overrides, PLL override inputs, spread-spectrum peak/step fields, charge pump fields, supervisor state overrides, prescaler/lane-level overrides, ASIC input mirrors, and bandgap/CP mirror fields.
- CR3 supervisor analog macros expose prescaler, RTUNE, bandgap, MPLLA/MPLLB miscellaneous controls, MPLLA/MPLLB override/ATB/control/reserved fields, MPLL power-control override/status/timer/calibration/DAC fields, SSC spread type fields, clock/reset power-up timers, RTUNE configuration/status/set-value fields, and analog output override/status fields for MPLL, RTUNE, bandgap, and PMIX.
- CR3 lane0 ASIC macros expose lane loopback and ACJTAG override fields; TX request, pstate, rate, width, MPLLB selection, data enable, beacon, async, reset, PMA data, DCC, clock-state, shift, and acknowledgement override fields; RX request/rate/reset/clock/data/adaptation/loopback output fields; and mirrored ASIC input/output status fields.
- CR3 lane0 TX power-control macros define P0, P0S, P1, and P2 state programming bits for analog refgen, VCM hold, clock/word-clock, reset, serial enable, digital clock, data enable, RX detect, vboost, and DCC compensation calibration. The same section defines TX power-up timing fields and DCC calibration bank/DAC control fields.
- CR3 lane0 TX/RX diagnostic macros expose TX clock alignment and LBERT controls, RX stat load/mask/match fields, stat/correlation source and shift selection, sampling windows, counter registers, calibration compare clock controls, and stat stop control.
- CR3 lane0 analog TX macros define analog TX override fields, termination code override, termination clock override, TX equalization override, analog status bits, TX DCC DAC override fields, fast-start/clock-loopback/ACJTAG override fields, and the first shift-only fields for `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS`.

## Control Flow

There is no software control flow in this chunk. The effective flow is imposed by hardware register programming:

- Consumers select a register offset from the paired `dpcs_4_2_3_offset.h` `ixDPCSSYS_*` definitions and combine it with this chunk's `__SHIFT` and `_MASK` field constants.
- Most override groups follow a value-plus-enable pattern, for example `*_OVRD_VAL` paired with `*_OVRD_EN`. Correct sequencing generally requires writing the value field before asserting the override-enable field.
- Interrupt handling is represented as status, mask, and clear register groups. Driver code must read status bits, use mask bits to suppress unwanted interrupts, and use the matching `*_IRQ_CLR` bit to acknowledge latched events.
- Power/clock/PLL/DCC groups imply hardware sequencing dependencies: ref clocks and bandgap/prescaler state feed MPLLA/MPLLB setup; PLL outputs feed lane TX/RX state; TX PSTATE and power-up timers govern analog/digital enable timing; DCC DAC request/update/ack fields require request/ack handshakes.

## State

- This header declares no software-owned state.
- Hardware state represented here includes interrupt latch/mask/clear state, PMA/PCS override state, supervisor reference-clock and PLL state, MPLLA/MPLLB analog and digital calibration state, RTUNE calibration state, lane0 TX/RX override and mirror state, TX power-state programming, DCC DAC calibration state, RX statistic counters, and analog TX equalization/termination/DCC state.
- Reserved masks such as `RESERVED_15_*` identify bits that should be preserved or avoided by register writers. Many registers are 16-bit field maps with masks ending in `L`.
- Some fields are wide multi-bit values split across adjacent registers, such as MPLL SSC peak/step fields, TX VCM/vboost timing fields, TX EQ leg pull enable/direction fields, and RX stat pattern/mask fields.

## Dependencies

- Depends on the paired offset header `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_offset.h`, which gives the `ixDPCSSYS_*` register addresses corresponding to these field masks.
- Included by `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` together with `dpcs_4_2_3_offset.h`, making this part of the DCN 3.1.6 resource register definition surface.
- Depends on AMD display register-access macros outside this chunk that use the conventional generated naming scheme: register name plus field name plus `__SHIFT`/`_MASK`.
- Adjacent generated DPCS versions (`dpcs_4_2_0`, `dpcs_4_2_2`, `dpcs_3_1_4`) contain matching or similar register groups, useful for cross-checking generated values but not authoritative for this ASIC revision.
- The hardware contract is external to the source tree slice: meanings such as DCC, RTUNE, MPLLA/MPLLB, PMA, PCS, ATE, OCLA, LBERT, and ACJTAG are register-interface concepts, not defined in this header.

## Risks

- Because this is generated register metadata, a wrong shift or mask silently causes bad hardware programming. The most sensitive fields in this chunk are PLL, clock, reset, power-state, DCC, TX equalization, termination, and analog override controls.
- The chunk starts after the first four `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` shift fields. Any per-register review that treats this chunk alone as complete would miss `RX_REQ_IRQ_MSK`, `RX_RATE_IRQ_MSK`, `RX_PSTATE_IRQ_MSK`, and `RX_ADAPT_REQ_IRQ_MSK` shifts from the previous lines.
- The chunk ends before the rest of `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS`; mask coverage and following TX analog measurement/power/ATB registers are outside this range.
- Many registers include `*_OVRD_EN` bits. Setting enable bits without a valid paired value can force unintended clocks, resets, data enables, PLL selections, loopbacks, or analog controls.
- Interrupt clear bits are single-bit write targets. Treating them like ordinary persistent status bits can clear interrupts unintentionally or fail to acknowledge latched events.
- Reserved bit masks are present throughout. Full-register writes that do not preserve reserved bits can alter undocumented hardware behavior.
- Several field groups encode multi-register values or handshakes. For example, DCC DAC select/request/update/ack fields and split timing/equalization fields require higher-level code to maintain ordering and combine pieces correctly.
- `DPCSSYS_CR3_SUP_DIG_IDCODE_LO` and `DPCSSYS_CR3_SUP_DIG_IDCODE_HI` expose only `DATA__SHIFT` in this visible slice, with no matching `_MASK` nearby. Consumers may need to treat the full register as data or consult adjacent/generated sources.

## Unresolved Cross-Chunk References

- The full beginning of `DPCSSYS_CR2_RAWLANEX_DIG_IRQ_CTL_IRQ_MASK` is immediately before this range and is required for a complete description of that register.
- The remainder of `DPCSSYS_CR3_LANE0_ANA_TX_OVRD_MEAS` and subsequent lane0 analog TX measurement/power/ATB register groups are immediately after this range.
- The generated header prologue, include guard, and earlier/later address blocks are outside this chunk.
- Actual read/write sites are mostly hidden behind AMD display register-access macros and resource tables; this chunk alone does not show which fields are exercised at runtime.
- Hardware sequencing rules for MPLL, RTUNE, DCC, PSTATE, analog TX equalization, and interrupt clearing must be confirmed against the display driver code and hardware documentation outside this line range.
