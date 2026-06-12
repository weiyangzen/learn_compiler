# Chunk Research: chunk_df5fd15ac3f9_0045

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 108057-110447

## Scope

This chunk is a generated bitfield shift/mask slice from the DCN 4.1.0 ASIC register header. It contains only C preprocessor `#define` constants and comment register headings; there are no functions, structs, enums, inline helpers, or executable statements.

The visible range starts inside the `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN` block: its heading is on line 108056, immediately before this chunk, while all six field macros are inside this chunk. The range then covers most of the CR2 lane 1 DPCS lane register field definitions and the beginning of the CR2 lane 2 definitions. It ends inside `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, after only the `RX_VCO_LD_VAL__SHIFT` macro; the remaining shift and mask macros for that register continue after line 110447.

Within the requested lines there are 2,181 visible `#define` directives under 210 visible register headings. The headings are mostly lane 1 register blocks, with 183 lane 1 headings and 27 lane 2 headings. The content is dominated by DPCS/DPCSSYS lane control fields for ASIC digital interfaces, power control, CDR/VCO/DPLL, RX adaptation/equalization/status, analog override/status, MPHY/PWM, and TX/RX analog control.

## APIs And Data Defined

The public API surface is the generated macro naming contract:

- `DPCSSYS_CR2_LANE<n>_<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `DPCSSYS_CR2_LANE<n>_<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field.
- Register heading comments, such as `//DPCSSYS_CR2_LANE1_DIG_ASIC_TX_ASIC_IN_0`, group the field macros but are not themselves C symbols.

The macros are field definitions, not register offsets. They must be used with the matching DCN 4.1.0 offset header, `dcn_4_1_0_offset.h`, which supplies the actual register addresses. Typical consumers combine an offset macro, a shift macro, and a mask macro through AMD display register update/read helpers.

Major visible register groups include:

- Lane 1 ASIC digital interface fields: loopback controls, TX/RX request/ack state, reset, invert, data enable, lane rate/width, `MPLLB_SEL`, detect-RX request/result, beacon, main/pre/post cursor, async TX/RX data, RX adaptation enable, RX CDR tracking, RX termination, RX equalization, and RX CDR/VCO load values.
- Lane 1 digital override fields: TX and RX override inputs/outputs for lane loopback, power state, rate, width, cursor/equalization settings, reset, ack/status overrides, lane-master coordination, clock state, DWORD clock sync, and analog output overrides.
- Lane 1 TX power-control fields: P-state configuration blocks `TX_PSTATE_P0`, `P0S`, `P1`, and `P2`; TX power-up timing; DCC CR bank address/data; DCC DAC control/range/select/ack/address; TX clock alignment and LBERT control.
- Lane 1 RX power/calibration/control fields: RX P-state blocks, RX power-up timing, VCO calibration control/time/status, CDR control/status, DPLL frequency/bounds, RX adaptation configuration and reset, adaptation/equalization status, DAC control selects, RX statistic match/control/count registers, MPHY PWM and low-speed termination controls, and RX LBERT error/control.
- Lane 1 analog digital-side overrides and status: TX override outputs, TX termination code overrides, TX EQ overrides, RX control/power/VCO overrides, RX calibration/DAC/AFE/CTLE/scope/slicer/IQ controls, analog status registers, MPHY override, signal detect override, and TX DCC DAC override outputs.
- Lane 1 analog register fields: TX measurement/power/alternate-bus/ATB/DCC/term-code/override-clock/misc/mux/VREG/reserved controls and RX clock/CDR/slicer/power/squelch/calibration/ATB/VDAC/CDR VREG/VREG control fields.
- Lane 2 beginning: lane override, TX override input/output, RX override input/output, RX override EQ, direct lane ASIC in, TX ASIC in/out, RX ASIC in, RX EQ in, and the start of RX CDR/VCO ASIC input fields.

The field widths are encoded by paired shifts and masks. Many fields are single-bit enables or statuses; others are multibit values such as `PSTATE`, `RATE`, `WIDTH`, `TX_MAIN_CURSOR`, `TX_PRE_CURSOR`, `TX_POST_CURSOR`, DFE taps, CTLE boost, VCO/ref load values, statistic selectors/counters, and analog calibration or trim values.

## Control Flow

There is no runtime control flow in this chunk. The macros affect behavior indirectly through compile-time expansion in DCN 4.1.0 display code.

The typical consuming flow is:

1. A DCN 4.1.0 implementation file includes `dcn_4_1_0_offset.h` and this `dcn_4_1_0_sh_mask.h` header.
2. Register table macros or field-access helpers paste symbolic register and field names into generated offset, shift, and mask identifiers.
3. Register update helpers use the offset to address MMIO and use the shift/mask constants to isolate or insert individual bitfields.
4. Hardware state changes occur in the DPCS/DPCSSYS lane only when the consuming code performs MMIO reads or writes.

The visible fields participate in lane bring-up and diagnostics flows: setting resets and data enables, requesting TX/RX transitions, selecting rates and widths, managing P-states and power-up delays, calibrating RX VCO/CDR, tuning equalization and cursor values, reading acknowledgements/status bits, and forcing override paths for debug or low-level PHY control.

## State And Data Effects

This chunk has no mutable program state and performs no reads or writes. Its constants describe hardware state layout.

State affected by consumers includes:

- TX lane state: readiness, reset, inversion, data enable, request/ack handshake, low-power disable, P-state, link rate/width, MPLL selection, RX-detect request/result, beaconing, async TX, and cursor/equalization controls.
- RX lane state: reset, inversion, data enable, request/ack/valid status, P-state, rate/width, adaptation enables, CDR tracking, spread-spectrum CDR, alignment, RX termination, equalizer taps, CTLE boost, VCO/ref load values, and adaptation status.
- Power and calibration state: TX/RX P-state control, power-up delays, DCC DAC access, VCO calibration timing/status, DPLL frequency and bounds, CDR controls, and MPHY/PWM controls.
- Debug and override state: software-forced versions of lane, TX, RX, EQ, analog, MPHY, signal-detect, DCC, clock, status, and measurement fields. Most override registers follow a value bitfield plus `*_OVRD_EN` or similarly named enable bitfield pattern.
- Statistic and test state: LBERT controls/errors, RX statistic match/control/count fields, OCLA, ATB measurement fields, and analog status fields.

Because these are bitfield constants, incorrect masks or shifts can corrupt adjacent fields while still compiling successfully. Reserved fields are also represented by masks and shifts; consumers should preserve reserved bits unless the hardware specification explicitly requires otherwise.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`; this chunk cannot identify MMIO addresses without it.
- The header is included by DCN 4.1.0 implementation files such as `display/dmub/src/dmub_dcn401.c`, `display/dc/irq/dcn401/irq_service_dcn401.c`, `display/dc/clk_mgr/dcn401/dcn401_clk_mgr.c`, `display/dc/resource/dcn401/dcn401_resource.c`, `display/dc/gpio/dcn401/hw_translate_dcn401.c`, and `display/dc/gpio/dcn401/hw_factory_dcn401.c`.
- Register access depends on AMD display MMIO helpers and register-field macros outside this chunk. Those helpers are responsible for applying the shift and mask constants correctly.
- Closely related DPCS headers under `include/asic_reg/dpcs/`, including `dpcs_3_1_4_sh_mask.h`, `dpcs_4_2_0_sh_mask.h`, `dpcs_4_2_2_sh_mask.h`, and `dpcs_4_2_3_sh_mask.h`, expose similar lane field layouts. They are useful comparison points but are not authoritative for DCN 4.1.0.
- Hardware semantics depend on the DPCS/DPCSSYS CR2 lane specification and generated register database, neither of which is visible in this chunk.

## Risks And Invariants

- Macro names are part of the API. Token-pasting register-field helpers require exact register names, field names, `__SHIFT`, and `_MASK` suffixes.
- Each writable/readable field should keep a coherent shift/mask pair. The chunk boundary breaks that invariant locally for `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, whose remaining macros are outside the requested range.
- The chunk start also depends on the previous line for the `DPCSSYS_CR2_LANE1_DIG_ASIC_LANE_ASIC_IN` heading. A report or parser that only reads headings inside this range may miss that the first six macros are grouped under that register.
- Lane 1 and lane 2 blocks are highly repetitive. Copy/paste or generation errors can compile while targeting the wrong lane prefix or carrying the wrong field width.
- Many fields are hardware-control or calibration fields. Wrong values can affect link training, PHY reset sequencing, signal integrity, power sequencing, RX lock, equalization, diagnostics, or debug overrides.
- Reserved masks are present throughout the chunk. Automated writers should avoid modifying reserved bits unless a higher-level hardware contract explicitly permits it.
- Several override registers use paired value and enable fields. Setting an override value without the corresponding enable, or enabling an override with stale value bits, can produce confusing hardware state.
- Some names appear to contain generated spelling quirks, for example `SHIFT_MASTER_LANE_ORVD_EN`. These should be treated as fixed generated API names, not manually corrected, unless all consumers and generated sources are updated consistently.

## Unresolved Cross-Chunk References

- Lines before 108057 contain the heading for the first visible register block and the preceding `DPCSSYS_CR2_LANE1_DIG_ASIC_RX_OVRD_OUT_0` block.
- Lines after 110447 contain the rest of `DPCSSYS_CR2_LANE2_DIG_ASIC_RX_CDR_VCO_ASIC_IN_1`, including `RESERVED_15_13__SHIFT`, `RX_VCO_LD_VAL_MASK`, and `RESERVED_15_13_MASK`, followed by more lane 2 register field groups.
- The matching offset macros that bind these field layouts to MMIO addresses are outside this chunk in `dcn_4_1_0_offset.h`.
- The consuming register tables and helper macros that decide which fields are actually read or written are outside this chunk in DCN 4.1.0 DMUB, IRQ, clock manager, resource, GPIO, PHY/DPCS, and register-access code.
- The generated source database or hardware documentation that explains legal values for multibit fields such as rates, P-states, cursor values, DFE taps, CTLE boost, VCO load values, statistic controls, and analog trims is not visible here.
