# Chunk Research: chunk_21d8de968914_0017

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`  
Line range: 38939-41350

## Scope

This chunk is a generated ASIC register field header segment for AMD DPCS 4.2.3. It contains preprocessor constants only: register block comments followed by `#define` macros for field shifts and masks. There are no functions, types, runtime branches, or storage definitions in this range.

Within the requested range there are 245 register comment groups and 2,167 field macros: 1,145 `__SHIFT` definitions and 1,022 `_MASK` definitions. The macros describe 16-bit register layouts using hexadecimal bit positions and masks, normally with reserved upper-bit fields such as `RESERVED_15_8`, `RESERVED_15_13`, or `RESERVED_15_2`.

## API Surface

The exported API is the macro namespace itself. Consumers include this header and compose register values by shifting field values with `...__SHIFT` and masking with `..._MASK`.

Major macro families visible here:

- `DPCSSYS_CR1_SUPX_ANA_MPLLA_*` and `DPCSSYS_CR1_SUPX_ANA_MPLLB_*`: analog MPLL A/B measurement, override, control, and reserved fields.
- `DPCSSYS_CR1_SUPX_DIG_MPLLA_*` and `DPCSSYS_CR1_SUPX_DIG_MPLLB_*`: digital MPLL power-control override/status/timer/calibration/DAC/SSC fields.
- `DPCSSYS_CR1_SUPX_DIG_CLK_RST_*`: background and reference power-up timing fields.
- `DPCSSYS_CR1_SUPX_DIG_RTUNE_*`: resistor-tune debug/config/status/set-value/calibration-code fields.
- `DPCSSYS_CR1_SUPX_DIG_ANA_*`: digital-to-analog override/status fields for MPLL, RTUNE, bandgap, and PMIX paths.
- `DPCSSYS_CR1_LANEX_DIG_ASIC_*`: lane ASIC-facing TX/RX override, ASIC input, output, EQ, CDR VCO, and OCLA fields.
- `DPCSSYS_CR1_LANEX_DIG_TX_*`: lane TX power-state, power-up timing, DCC DAC, clock-align, and LBERT fields.
- `DPCSSYS_CR1_LANEX_DIG_RX_*`: lane RX power-state, VCO calibration, CDR, DPLL, adaptive control, status-counter, and LBERT fields.
- `DPCSSYS_CR1_LANEX_DIG_MPHY_*`: MPHY RX PWM, LS termination, and clock-stable count fields.
- `DPCSSYS_CR1_LANEX_DIG_ANA_*`: lane digital/analog TX/RX override, DAC, AFE, slicer, phase-adjust, status, signal-detect, and TX DCC fields.
- `DPCSSYS_CR1_LANEX_ANA_TX_*`: lane TX analog override/measurement/power/alternate-bus and the start of ATB measurement fields.

Representative field patterns include:

- Override pairs such as `OVRD_*` plus corresponding `*_REG` or `*_OVRD_EN` bits.
- Power-state fields for P0/P0S/P1/P2 with enable, reset, calibration, data/clock, impedance, common-mode, VCO, and adaptation settings.
- Status fields exposing lock, calibration result, DAC selection, VCO counters, CDR state, adaptation thresholds, and statistic counters.
- Banked-control helpers such as CR bank address/data fields for TX DCC and RX adaptation blocks.

## Control Flow

There is no runtime control flow. The apparent sequencing is register-map ordering:

1. The chunk begins in the middle of the SUPX MPLLA analog family at `DPCSSYS_CR1_SUPX_ANA_MPLLA_ATB2`.
2. It completes the remaining MPLLA analog entries and then mirrors nearly the same analog layout for MPLLB.
3. It defines digital MPLL A and B power-control/status/timer/calibration fields, followed by clock/reset, RTUNE, and digital/analog bridge controls.
4. It transitions into lane-wide ASIC interface fields, then lane TX control, then lane RX control/status/calibration fields.
5. It ends after entering lane analog TX measurement registers, with `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` complete but the following ATB/TX analog groups outside this chunk.

Any operational sequencing, such as enabling overrides before writing values or waiting for lock/status bits, is implied by the field names and must be implemented by driver code outside this header.

## State And Data Model

The state modeled here is hardware register state, not C program state. Each macro names a field in a 16-bit DPCS register. `__SHIFT` constants identify the least-significant bit of the field. `_MASK` constants identify the complete bit range for fields that have explicit masks in this generated header.

Important state categories visible in this chunk:

- MPLL analog state: measurement muxes, PLL/bias controls, charge-pump controls, standby, lock calibration, VREG bypasses, DLL/divider controls, and analog test/bypass signals.
- MPLL digital state: override selection, fast power-up/lock bits, feedback/pixel clock enable, FSM state, lane-side state, output/feedback clock state, calibration/reset/analog enable/lock status, timers, DAC ranges, and SSC spread type.
- RTUNE state: debug selection, target values for RX/TX up/down paths, status values, counter configuration, and TX calibration code.
- Lane TX state: ASIC override values, TX power-state presets, impedance and DCC DAC controls, term-code overrides, equalization controls, loopback/test controls, fast-start, and clock alignment.
- Lane RX state: power-state presets, VCO calibration controls/status, CDR controls/status, DPLL frequency/bounds, adaptation config/status for ATT/VGA/CTLE/DFE taps, slicer/DAC controls, statistic counters, and signal-detect thresholds.
- Analog bridge state: explicit digital override outputs into analog TX/RX, AFE, VCO, DAC, DCC, MPHY, termination, signal-detect, and measurement buses.

Reserved fields are part of the generated register contract and should be preserved by read-modify-write users unless a hardware programming guide says otherwise.

## Dependencies

This chunk depends on the surrounding generated register map for complete usefulness:

- Address/offset macros are not in this `*_sh_mask.h` chunk. Call sites need matching register address definitions, commonly from companion `*_d.h` or register offset headers in the same ASIC register directory.
- The macros are inert without driver helpers that perform MMIO reads/writes and apply the shift/mask convention.
- Many A/B and TX/RX groups are structurally mirrored; code that programs both MPLLs or lanes may depend on the naming symmetry across chunks.
- Hardware semantics such as valid enumerated values, reset defaults, timing requirements, and write-one/self-clear behavior are not encoded here, except where a field name hints at it, for example `SELF_CLEAR_DISABLE`, `ACK`, `LOCK`, or `STAT`.

No local includes, function calls, external symbols, or C declarations appear in this line range.

## Risks

- Because this is generated hardware ABI data, incorrect edits can silently break register programming. Bit positions and masks should be treated as source-of-truth generated artifacts, not manually refactored.
- Several fields define a shift but no explicit same-field mask in this chunk, especially in analog 8-bit-style groups where only the reserved field has a mask. Consumers must not assume every `__SHIFT` has a matching `_MASK`.
- Reserved masks occupy large parts of many 16-bit registers. Writes that do not preserve reserved bits can affect undocumented hardware behavior.
- Names include apparent hardware spelling quirks such as `TUNNING`, `FITER`, and `TRESH`. Renaming them for spelling would break generated API compatibility with existing users.
- Override fields can bypass hardware-managed state. Misuse by downstream code could force clocks, resets, calibration, or analog controls into invalid combinations.
- Status and control fields are adjacent in the same header but not typed differently. Read-only versus writeable behavior must come from external documentation or driver usage, not these macros.

## Unresolved Cross-Chunk References

- The previous chunk contains the start of the MPLLA analog family, including `DPCSSYS_CR1_SUPX_ANA_MPLLA_MISC2`, `DPCSSYS_CR1_SUPX_ANA_MPLLA_OVRD`, and `DPCSSYS_CR1_SUPX_ANA_MPLLA_ATB1`, which this chunk continues at `MPLLA_ATB2`.
- The next chunk continues after `DPCSSYS_CR1_LANEX_ANA_TX_ATB1` with `DPCSSYS_CR1_LANEX_ANA_TX_ATB2` and later lane analog TX groups.
- Matching register address definitions and any generated field-default tables are outside this chunk.
- Actual call sites that use these macros to program DPCS MPLL, lane TX/RX power states, RX adaptation, CDR/DPLL, DCC, or signal-detect flows are outside this header segment.
