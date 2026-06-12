# Chunk Research: chunk_3466b396c1d2_0037

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 88725-91120

## Scope

This chunk is a generated-style slice of the DCN 4.1.0 shift/mask header for AMD display hardware registers. It defines C preprocessor constants for bit-field positions and masks. The range is data-only: there are no functions, structs, enums, includes, conditionals, or executable statements.

The slice starts in the middle of the `DPCSSYS_CR1_LANE1` register family at `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_DAC_CTRL_SEL_1` and ends in the middle of the `DPCSSYS_CR1_LANE2` statistics counter family at `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_5`. Within the requested lines there are 2,178 `#define` entries: 1,089 `__SHIFT` macros and 1,089 matching `_MASK` macros.

## APIs And Data Defined

The public surface is a set of macro constants named:

- `<REGISTER>__<FIELD>__SHIFT` for the field bit offset.
- `<REGISTER>__<FIELD>_MASK` for the field mask value.

All values are compile-time integer literals. The visible masks are mostly 16-bit register masks with an `L` suffix, such as `0xFFFFL`, `0x7FFFL`, or bit-range masks like `0x03E0L`. Shift values are hexadecimal bit positions such as `0x0`, `0x5`, `0xa`, and `0xf`.

Major visible register groups are:

- `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_*`: tail of lane 1 receiver adaptation controls, including DFE DAC select fields, CR bank address/data, and related status controls.
- `DPCSSYS_CR1_LANE1_DIG_RX_STAT_*`: lane 1 receiver statistic load values, match patterns, statistic control registers, sample counters, counter outputs, calibration comparator clock control, and stop control.
- `DPCSSYS_CR1_LANE1_DIG_MPHY_RX_*`: lane 1 MPHY receive PWM, termination, and PWM clock stable count controls.
- `DPCSSYS_CR1_LANE1_DIG_ANA_*`: digital-to-analog override/status definitions for TX, RX, VCO, DAC, AFE, slicer, IQ phase, calibration DAC control, signal-change enable, phase adjust clock, SIGDET, MPHY, and DCC DAC paths.
- `DPCSSYS_CR1_LANE1_ANA_TX_*` and `DPCSSYS_CR1_LANE1_ANA_RX_*`: analog lane 1 TX/RX control, override, measurement, ATB, calibration, clock, power, CDR, slicer, squelch, VDAC, and regulator fields.
- `DPCSSYS_CR1_LANE2_DIG_ASIC_*`: start of lane 2 ASIC-facing override/input/output fields for lane, TX, RX, EQ, CDR/VCO, OCLA, and additional override registers.
- `DPCSSYS_CR1_LANE2_DIG_TX_PWRCTL_*`: lane 2 TX power-state, power-up timing, and DCC DAC control fields.
- `DPCSSYS_CR1_LANE2_DIG_RX_PWRCTL_*`, `RX_VCOCAL_*`, `RX_CDR_*`, `RX_DPLL_*`, `RX_ADPTCTL_*`, and `RX_STAT_*`: lane 2 RX power-state, VCO calibration, CDR, DPLL bounds, adaptation configuration/status, DFE/slicer offsets, and receiver statistics fields.

Representative field categories include enable bits, override bits, power state controls, calibration request/acknowledge/status flags, adaptation engine controls, DFE tap codes, CTLE/VGA/ATT values, VCO calibration counters, CDR frequency/code fields, TX/RX termination codes, DAC ranges/selectors, data masks, match patterns, sample counters, and reserved bit ranges.

## Control Flow

There is no runtime control flow in this chunk. The definitions are consumed by other C code through preprocessor expansion.

The normal consuming flow is:

1. A DCN 4.1.0 driver source includes this `*_sh_mask.h` header with the matching offset header.
2. Register helper macros paste symbolic register and field names into `__SHIFT` and `_MASK` identifiers.
3. Call sites use the mask and shift constants to prepare MMIO register writes or decode register reads.

This chunk therefore contributes bit layout metadata, not behavior. Any sequencing requirements such as power-state transitions, calibration waits, reset toggling, or status polling live in driver code outside this header.

## State And Side Effects

The macros describe hardware register state but do not mutate it. Visible state domains include:

- Lane 1 RX adaptation/statistics and analog TX/RX state.
- Lane 2 ASIC override state, TX/RX power control state, VCO calibration state, CDR/DPLL state, adaptation state, and RX statistic state.
- Status and completion fields such as `*_DONE`, `*_ACK`, `*_STATUS`, `*_STAT`, and `*_READY`-style fields where present.
- Reserved bit fields that must generally be preserved by read-modify-write consumers.

Side effects happen only when downstream code writes registers using these masks. Important side-effect-prone fields in this range include reset fields, override enable fields, power-state fields, calibration controls, DCC DAC selectors, and statistic counter start/stop/pause/clear fields.

## Dependencies

This header chunk depends on the generated naming contract shared across AMD DC register headers:

- Matching register offset macros should exist in the corresponding DCN 4.1.0 offset header.
- Consumers expect every field to have both a `__SHIFT` and `_MASK` macro. This chunk satisfies that pairing for all 1,089 visible fields.
- Register access helpers elsewhere depend on exact token spelling. For example, a helper referencing `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CTL1__STAT_CLK_EN_MASK` requires this exact macro name.
- Hardware documentation or generation scripts define the underlying bit layout; the header itself has no validation logic.

The lane 2 definitions mirror many lane 1 patterns, but this chunk is not a complete lane-to-lane comparison because it starts after earlier lane 1 definitions and ends before lane 2 is complete.

## Risks

- Incorrect mask/shift values would directly corrupt MMIO bitfield access. The file is generated-style and should not be hand-edited without regenerating or validating against the hardware source.
- Reserved fields are explicitly defined. Consumers that write whole registers without preserving reserved masks can alter undocumented hardware state.
- Several registers contain control bits for calibration, resets, power states, overrides, and statistic counter operation. A mistaken field selection can produce hardware bring-up, link-training, or signal-integrity failures.
- The chunk boundaries split logical register families. A reviewer using only this report should not assume lane 1 or lane 2 coverage is complete.
- Macro names are long and mechanically similar. Copy/paste errors between `LANE1` and `LANE2`, `TX` and `RX`, or `EVEN` and `ODD` fields are a realistic integration risk in consumers.

## Unresolved Cross-Chunk References

- The preceding chunk contains the earlier part of `DPCSSYS_CR1_LANE1`, including the beginning of its RX adaptation controls before `DAC_CTRL_SEL_1`.
- The following chunk contains the continuation after `DPCSSYS_CR1_LANE2_DIG_RX_STAT_STAT_CNT_5`, likely including the remaining lane 2 statistic counters and later lane 2 or subsequent lane register families.
- Matching address/offset definitions for these symbolic registers are outside this chunk and must be checked in the corresponding `dcn_4_1_0_offset.h` region.
- Runtime users of these macros are outside this header. Any actual control-flow semantics for resets, calibration, power-up timing, DPLL/CDR programming, and statistic collection must be resolved in AMD DC driver source files that include this generated mask header.
