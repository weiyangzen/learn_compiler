# Chunk Research: chunk_424e3b5b185c_0018

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 41351-43797

## Scope

This chunk is a generated AMD DPCS 4.2.3 ASIC register shift/mask header slice. It contains C preprocessor constants only; there are no functions, structs, enums, includes, or executable statements in the requested range.

The slice starts in the middle of the `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` register field list and ends in the middle of the `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0` mask list. Within those boundaries it defines 2,157 `#define` lines across 288 register-name groups: 1,217 `__SHIFT` definitions and 940 `_MASK` definitions. The imbalance is expected in this generated style because some fields only expose shifts in the visible portion, while many reserved, status, counter, and wider fields expose both shifts and masks.

The chunk covers two large hardware address domains:

- The tail of `DPCSSYS_CR1` lane-x analog/digital definitions: lane transmit/receive analog controls, raw-lane PCS/PMA exchange fields, lane FSM status/control, IRQ controls, and TX/RX control/status registers.
- The beginning and middle of `DPCSSYS_CR2` supervisor definitions after the `addressBlock: dpcssys_cr2_rdpcstxcrind` marker: supervisor reference-clock/MPLL override inputs, PLL spread-spectrum and charge-pump fields, supervisor ASIC inputs, analog bandgap/MPLL controls, MPLL power-control/status/timer/calibration fields, clock/reset power-up timing, RTUNE controls/status, and the start of supervisor analog MPLL override outputs.

## APIs And Data Defined

The exported interface is a generated hardware bitfield macro contract:

- `DPCSSYS_<REGISTER>__<FIELD>__SHIFT` gives the bit offset of a field within a hardware register.
- `DPCSSYS_<REGISTER>__<FIELD>_MASK` gives the field bit mask, usually as a 16-bit-looking hexadecimal literal with an `L` suffix.

No register addresses are defined in this chunk. Consumers must pair these field macros with the companion DPCS register offset header for the same ASIC generation.

Visible CR1 lane analog TX definitions include ATB measurement selection, DCC DAC and control override fields, termination-code update/reset/override controls, clock override controls, TX miscellaneous peaking/slew/inversion/vreg fields, and reserved/NC fields for generated layout preservation. The chunk starts after the first three `TX_ATB1` fields, so `MEAS_ATB_GD`, `MEAS_ATB_VDDH`, and `OVERRIDE_RXDETREF` are outside this range.

Visible CR1 lane analog RX definitions include CDR clock enable and VCO startup fields, IQ phase and loopback clock overrides, CDR/deserializer word-clock and phase-detector controls, slicer controls, RX power controls, signal-quality threshold/response fields, calibration mux controls, ATB/regref controls, ATB measurement selections, force controls, and reserved fields.

Visible CR1 raw-lane digital PCS exchange definitions include TX and RX override inputs/outputs, PCS input/output status, RX adaptation acknowledgement/FOM and transmitter pre/main/post direction fields, lane-number fields, ATE override controls, RX equalization delta/IQ and PH2 calibration fields, and TX/RX termination controls.

Visible CR1 digital FSM definitions include global FSM override/control fields, memory-address and status monitors, many fast-start/calibration/adaptation state selectors for RX and TX bring-up, common-calibration MPLL/RCAL status fields, fast-flag status bits, CR lock, TX DCC flags/status, OCLA selection, TX equalization update flags, and RX IQ phase-offset fields.

Visible CR1 IRQ definitions include reset/request/rate/pstate/adaptation interrupts and clear bits for RX, lane transceiver mode interrupts, RX PH2 calibration request/disable interrupts, lane RX-to-TX serial loopback interrupts, DCC on-demand IRQs, TX reset/request IRQs, and two IRQ mask registers. These macros expose separate status, clear, and mask field names where the hardware distinguishes latch state, acknowledgement, and interrupt enable/masking.

Visible CR1 PMA and TX/RX control definitions include lane/supervisor PMA override inputs/outputs, TX and RX PMA input/output status fields, lane RTUNE control, MPHY override fields, RX adaptation override output, TX FSM/clock/DCC status/OCLA controls, RX FSM/LOS/data-enable/adaptation status controls, and ATE-specific RX/TX PCS override registers.

Visible CR2 supervisor digital definitions include IDCODE placeholders, reference-clock override input controls, MPLLA/MPLLB div and HDMI clock override inputs, MPLLA/MPLLB override inputs, spread-spectrum peak and step-size fields, charge-pump override inputs, supervisor override inputs/outputs, prescaler and level override inputs, debug selection, MPLLA/MPLLB ASIC input mirrors, generic ASIC input fields, level and bandgap ASIC inputs, and charge-pump ASIC input fields.

Visible CR2 supervisor analog definitions include prescaler control, RTUNE analog control, bandgap control and measurement switch fields, MPLLA/MPLLB miscellaneous fields, MPLLA/MPLLB analog override controls, ATB selections, PLL control registers, and reserved MPLL analog registers.

Visible CR2 MPLL power-control definitions include mirrored MPLLA and MPLLB blocks for MPLL override outputs, power-control status, DAC max-range, lock and generic timers, PCLK stable timers, calibration values, analog DAC outputs, and SSC spread-type fields.

Visible CR2 clock/reset and RTUNE definitions include bandgap and reference power-up timing, reference VPHUD controls, RTUNE debug/config/status, set-value and status registers for RX/TXDN/TXUP, RTUNE timing counters, and a TX calibration code field.

The final visible CR2 analog override-output definitions include complete MPLLA override-output fields for enable/reset/calibration/divider/feedback/gearshift/standby/override-select state, MPLLA analog integral and charge-pump proportional/integral output fields, and most of the equivalent MPLLB override-output register zero. The last `MPLLB_OVRD_OUT_0__OVRD_SEL_MASK` is outside the requested line range.

## Control Flow

There is no direct runtime control flow in this chunk. All behavior is indirect through downstream driver code that includes this header and uses the macros in register access helpers.

The implied consumer flow is:

1. AMDGPU/DC code includes this DPCS 4.2.3 shift/mask header together with the matching register-offset header.
2. Register tables or helper macros bind address, shift, and mask names into register-access structs or direct read/modify/write calls.
3. Runtime code programs DPCS hardware by writing override, enable, reset, calibration, clock, lane routing, PLL, RTUNE, IRQ, and status bits using these constants.
4. Runtime code reads and extracts status fields for FSM state, calibration progress, IRQ state, PLL power state, RTUNE results, adaptation state, lane exchange status, and analog monitor/debug output.

Several groups imply hardware sequencing even though the sequence is not implemented here. Examples include TX/RX lane bring-up, RX adaptation and calibration, DCC/RTUNE calibration, PLL power-up/lock timing, IRQ latch/clear/mask handling, and PMA/PCS exchange during link training or diagnostics.

## State And Data Effects

The macros allocate no memory and mutate no software state by themselves. State effects occur only when external code uses these constants against memory-mapped or indirect DPCS registers.

Hardware state represented by this chunk includes:

- Lane TX analog measurement, DCC DAC, termination, clock, vreg, peaking, slew, and inversion controls.
- Lane RX clock/CDR/deserializer, slicer, power, signal-quality, calibration, ATB measurement, and force-control state.
- PCS/PMA override inputs and outputs that bridge raw lane digital logic with analog PMA state.
- RX adaptation, equalization, PH2 calibration, TX pre/main/post direction, termination, loopback, and ATE test-mode control/status fields.
- FSM override, fast-state, common-calibration, DCC, OCLA, and lock/status monitor fields.
- Per-lane IRQ status, clear, and mask fields for RX/TX requests, resets, rates, p-states, adaptation, PH2 calibration, lane mode changes, loopback, and DCC on-demand events.
- Supervisor reference-clock, MPLLA/MPLLB clock/PLL override, spread-spectrum, charge-pump, level, bandgap, prescaler, RTUNE, and power-up timing state.
- MPLLA/MPLLB power-control status, timers, DAC ranges, calibration values, and analog override output readbacks.

If a macro is wrong, the header will usually still compile. The failure mode would be incorrect hardware programming or status interpretation: stuck or skipped lane calibration, incorrect PLL lock/power sequencing, bad RTUNE/termination values, broken link training, missed or uncleared IRQs, invalid analog test-bus readings, or incorrect debug/status reporting.

## Dependencies

This chunk depends on the rest of the generated DPCS 4.2.3 header set:

- The include guard, generation provenance, earlier `DPCSSYS_CR1` definitions, and the first fields of `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` are outside this range.
- The matching register-offset header is required because this file only provides field shifts and masks.
- Field semantics, access type, reset value, write-one-to-clear behavior, read-only/write-only behavior, and hardware side effects are not encoded here; they come from the ASIC register database and hardware specification.
- Runtime AMDGPU/DC code is expected to combine these names with generated register lists and access helpers. Any name drift breaks compilation in consumers; any bit drift may compile but program the wrong hardware bits.
- Similar DPCS headers for other ASIC versions may define near-identical names with different field availability or bit layouts, so consumers must not mix generation-specific offset and mask headers.

The language-level dependency is only the C preprocessor. There are no link-time symbols in this range.

## Risks And Invariants

- Boundary risk: the chunk starts mid-register at `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` and excludes its line-41347 comment plus bit positions 0-2. A merged report must recover those from the previous chunk.
- Boundary risk: the chunk ends before `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0__OVRD_SEL_MASK` and before `MPLLB_OVRD_OUT_1`, `MPLLB_OVRD_OUT_2`, and later analog/RTUNE status groups. A merged report must recover those from the next chunk.
- Shift/mask alignment is the core invariant. Each `_MASK` must match the width and position implied by its corresponding `__SHIFT`; this generated file does not validate that relationship.
- Many low-level controls are mirrored between MPLLA and MPLLB, or between TX/RX paths. Mechanical generation drift in one mirror can affect only one PLL or one lane direction while leaving neighboring macros apparently correct.
- IRQ fields are dense and semantically close. Confusing status, clear, and mask macros can leave interrupts latched, acknowledge the wrong event, or suppress required IRQ delivery.
- Reserved and `NC` masks are still part of the generated layout contract. Consumers should preserve reserved bits unless the hardware specification says otherwise.
- PLL, clock, reset, power-up timer, and RTUNE fields are sequencing-sensitive. Incorrect constants may cause intermittent link bring-up or calibration failures rather than deterministic software crashes.
- Many literals use an `L` suffix and high-bit masks such as `0x8000L`. Consumers should avoid signed-width assumptions when shifting or composing values.

## Unresolved Cross-Chunk References

- Lines before 41351 contain the start of `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` and preceding CR1 TX analog controls including `TX_OVRD_MEAS`, `TX_PWR_OVRD`, and `TX_ALT_BUS`.
- Lines after 43797 contain the missing `DPCSSYS_CR2_SUP_DIG_ANA_MPLLB_OVRD_OUT_0__OVRD_SEL_MASK` and the following `MPLLB_OVRD_OUT_1`, `MPLLB_OVRD_OUT_2`, analog RTUNE override output, analog status, and later DPCS definitions.
- The matching DPCS 4.2.3 register offset file is required to map these field macros to actual hardware register addresses.
- Runtime users in AMDGPU display, link training, PHY, PCS/PMA, IRQ, PLL, RTUNE, and diagnostics code are outside this header chunk.
- The ASIC register generator or hardware database that proves field widths, reset values, access permissions, and side effects is not visible in this source range.
