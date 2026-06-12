# Chunk Research: chunk_98578caf8a5e_0081

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 195304-197699

## Scope

This chunk is a generated-style register bitfield section for DCN 3.2.0 C20 PHY CR4 lane 1. It contains only preprocessor constants: `__SHIFT` bit positions and `_MASK` bit masks for 16-bit PHY register fields. There are no C functions, structs, enums, or executable statements in this range.

The line range starts inside the `C20_PHY_CR4_LANE1_DIG_ASIC_TX_OVRD_IN_5` macro group, after its `__SHIFT` definitions and first masks, and ends inside `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_AFE_OVRD_IN_0`, before that register's remaining fields and masks.

## APIs and Entry Points

- Public API surface is the macro namespace itself. Consumers include this header to construct register values, extract register fields, or populate generated register tables using names of the form `C20_PHY_CR4_LANE1_<block>__<field>__SHIFT` and `C20_PHY_CR4_LANE1_<block>__<field>_MASK`.
- The chunk defines 2168 `#define` entries. Each complete register group is introduced by a comment naming the register, followed by matching shift and mask macros for each field.
- Major TX-side groups covered here include:
  - ASIC TX override/status and lane input groups: `DIG_ASIC_TX_OVRD_OUT`, `DIG_ASIC_LANE_ASIC_IN`, `DIG_ASIC_TX_ASIC_IN_0` through `_3`, `DIG_ASIC_TX_ASIC_OUT`, and `DIG_ASIC_TX_OVRD_MISC`.
  - TX power control groups: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `_5`, `TX_CTL`, and `TX_STATUS`.
  - TX DCC, statistic, clock alignment, LBERT, level calculation, and FIFO groups: `DIG_TX_DCC_CTL_*`, `DIG_TX_STAT_*`, `DIG_TX_CLK_ALIGN_*`, `DIG_TX_LBERT_*`, `DIG_TX_LVL_CALC_STAT`, and `DIG_TX_FIFO_CTL`.
  - Analog transfer TX groups: `DIG_ANA_XF_TX_OVRD_OUT_0` through `_3`, termination-code override groups, analog DCC control/calibration groups, TX stat/EQ override and output groups, `TX_STAT_IN_0`, and analog control registers `TX_ANA_CREG00` through `TX_ANA_CREG05` plus CREG override groups.
- Major RX-side groups covered here include:
  - ASIC RX override/input/output groups: `DIG_ASIC_RX_OVRD_IN_0` through `_4`, `RX_OVRD_SIGDET_IN`, `RX_OVRD_VCO_IN`, `RX_OVRD_EQ_IN_0` through `_11`, `RX_OVRD_OUT_0`, `RX_ASIC_IN_0` through `_3`, `RX_CDR_VCO_ASIC_IN`, `RX_EQ_ASIC_IN_0` through `_2`, `RX_ASIC_OUT_0`, and `RX_OVRD_MISC`.
  - RX power, VCO calibration, LBERT, CDR, DPLL, adaptation, statistic, and IQC control groups: `DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_LBERT_*`, `DIG_RX_CDR_*`, `DIG_RX_DPLL_*`, `DIG_RX_ADPTCTL_*`, `DIG_RX_STAT_*`, and `DIG_RX_IQC_CTL_*`.
  - Analog transfer RX groups near the end: `DIG_ANA_XF_RX_CTL_OVRD_OUT`, RX power override outputs, signal detect calibration, VCO override outputs, calibration mux/control registers, VDAC/DAC controls, RX analog trim, DAC override/selection, DCC calibration DAC range, and the first fields of `RX_AFE_OVRD_IN_0`.

## Control Flow

There is no runtime control flow in this chunk. The effective "flow" is declarative:

- A register comment identifies the register.
- One or more `__SHIFT` constants assign field start bit positions.
- Corresponding `_MASK` constants encode the field width and location.
- Most override-oriented registers pair a functional value bit or field with an adjacent `*_OVRD_EN` bit, allowing driver code to distinguish a requested override value from whether the override is enabled.
- Status-oriented groups expose fields such as acknowledgements, detect results, calibration status, adaptation done flags, state fields, counters, error values, and EQ/DFE codes.

## State Represented

- TX control state represented in this chunk includes reset/invert/data enable/request/low-power controls, P-state selection, lane width/rate, MPLL selection, TX detect request, disable/beacon controls, voltage/current boost levels, pre/main/post cursor values, DCC range, TX acknowledgements, and calibration status.
- TX power state is represented across P0/P0S/P1/P2 controls for analog reference generation, VCM hold, analog clock/reset/serializer enables, digital clock/data enables, RX detect/vboost allowances, DCC enable, bleeder enables, and word clock enables.
- TX diagnostic and calibration state includes power-up timing, DCC IDAC offsets, statistic comparators/counters, clock-alignment controls/status, LBERT control and pattern words, level calculation status, FIFO controls, termination code overrides, analog DCC calibration controls/data, EQ override values, EQ output/status values, and analog CREG control bits.
- RX control state includes reset/invert/data enable/request/low-power controls, P-state/rate/width, DFE bypass, CDR/VCO load values, signal detect thresholds/timers/filters, EQ presets and tap override fields, CDR/divider controls, adaptation configuration, adaptation reset bits, status codes for ATT/VGA/CTLE/DFE taps, DFE VDAC offsets, RX statistics, IQC reset/config/status, RX analog power enables, signal-detect calibration, VCO tuning, calibration muxes, DAC controls, AFE trim, and the beginning of AFE override controls.
- Reserved fields are explicitly exposed as masks. They are part of the register layout contract but should generally be preserved or ignored by consumers rather than assigned arbitrary semantic meaning.

## Dependencies

- This header depends only on the C preprocessor. The constants are plain numeric macros, mostly 16-bit masks with an `L` suffix and hexadecimal shift values.
- Driver code elsewhere must provide register-address definitions, register read/write helpers, and field composition/extraction helpers. This chunk supplies only bit positions and masks, not register offsets or access methods.
- Correct use depends on consistent naming with companion DCN 3.2.0 register headers, especially address/offset headers for the same `C20_PHY_CR4_LANE1` register names.
- Consumers must know the hardware programming model for C20 PHY CR4 lane 1. The header names expose likely intent, but legal values, sequencing requirements, reset defaults, and side effects are not described here.

## Risks and Invariants

- The chunk boundary truncates two register groups. Any per-register analysis or generated consumer must merge the missing earlier/later lines for `DIG_ASIC_TX_OVRD_IN_5` and `DIG_ANA_XF_RX_AFE_OVRD_IN_0`.
- Field names are duplicated across TX/RX and across ASIC/ANA_XF domains with different prefixes. Consumers must use the full macro name; shortening names can mix unrelated fields such as ASIC input controls and analog override controls.
- Many masks cover multi-bit signed-looking or calibration-looking values, but the macros do not encode signedness, legal range, units, reset values, or write permissions.
- Override registers commonly have value and enable fields adjacent to each other. Setting a value mask without the corresponding `*_OVRD_EN` mask may have no hardware effect, while setting override enables incorrectly can force PHY behavior away from firmware or automatic control.
- Reserved masks are present for layout completeness. Writing reserved bits can be risky unless caller code follows a read-modify-write pattern or documented reset value.
- Status and control fields share similar naming in adjacent groups. For example `TX_ACK`, `DETRX_RESULT`, and calibration status appear in both override and ASIC output contexts; read/write direction is not inferable from these macros alone.
- The macros assume the generated hardware specification is correct. Any typo in bit position or mask would compile cleanly and could only be caught by hardware validation or cross-checking against the source register database.

## Unresolved Cross-Chunk References

- Lines before 195304 contain the start of `C20_PHY_CR4_LANE1_DIG_ASIC_TX_OVRD_IN_5`, including its register comment, all `__SHIFT` macros, and the first masks for fields such as `TX_DCC_CTRL_RANGE` and related override controls.
- Lines after 197699 contain the rest of `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_AFE_OVRD_IN_0`, including additional shift definitions, masks, and the following RX analog AFE groups.
- Register address definitions for the named registers are outside this chunk, likely in companion generated ASIC register offset headers. Without those, this chunk cannot identify absolute MMIO addresses.
- Runtime users of these macros are outside this file. The chunk does not show which DCN/DMUB/PHY driver paths program TX/RX power states, DCC calibration, adaptation, CDR/VCO, LBERT, or analog override registers.
- Hardware sequencing constraints are external. This chunk does not indicate which fields are safe to write live, which require power-state transitions, or which are read-only status fields despite having masks.
