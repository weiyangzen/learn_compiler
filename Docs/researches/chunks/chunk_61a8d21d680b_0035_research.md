# Chunk Research: chunk_61a8d21d680b_0035

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 83488-85883

## Scope

This chunk is a generated AMD DCN 3.2.0 ASIC register field mask/shift header segment. It contains no functions, structs, enums, includes, conditional compilation, or executable control flow. The visible API surface is a dense set of C preprocessor constants for `C20_PHY_CR0_LANEX_DIG_*` PHY lane register fields, giving each field a `__SHIFT` value and a matching `MASK` value for 16-bit register-style bit packing.

The range contains 2,396 source lines, including 2,167 `#define` macros and 229 register group comments. It starts in the middle of `C20_PHY_CR0_LANEX_DIG_ASIC_TX_ASIC_IN_2` and ends in the middle of `C20_PHY_CR0_LANEX_DIG_ANA_XF_RX_ANA_IQC_BYPASS_ADJUST_CLK`, so both boundary groups depend on adjacent chunks for complete field coverage.

## API Surface

The exported API is purely macro-based. Consumers include this header and combine the generated `*_MASK` and `*__SHIFT` constants with register read/modify/write helpers elsewhere in the AMDGPU/DCN driver tree.

Visible macro naming follows:

- `C20_PHY_CR0_LANEX_DIG_<BLOCK>_<REGISTER>__<FIELD>__SHIFT`
- `C20_PHY_CR0_LANEX_DIG_<BLOCK>_<REGISTER>__<FIELD>_MASK`

The covered register families are:

- TX ASIC interface fields: tail of `ASIC_TX_ASIC_IN_2`, then `ASIC_TX_ASIC_IN_3`, `ASIC_TX_ASIC_OUT`, and `ASIC_TX_OVRD_MISC`.
- TX power control: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, power-up timing registers `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_5`, `TX_CTL`, and `TX_STATUS`.
- TX DCC/stat/clock alignment/LBERT/FIFO fields: `TX_DCC_CTL_*`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_LVL_CALC_STAT`, and `TX_FIFO_CTL`.
- TX analog transfer/override fields: `ANA_XF_TX_OVRD_OUT_0` through `_3`, term-code override registers, DCC configuration/calibration registers, status/equalization override and output registers, `TX_STAT_IN_0`, and analog control registers `TX_ANA_CREG00` through `TX_ANA_CREG05` plus override enables.
- RX ASIC override and interface fields: `ASIC_RX_OVRD_IN_0` through `_4`, signal detect/VCO/equalization overrides, `ASIC_RX_OVRD_OUT_0`, `ASIC_RX_ASIC_IN_0` through `_3`, CDR VCO/equalization ASIC inputs, `ASIC_RX_ASIC_OUT_0`, `ASIC_RX_OVRD_MISC`, and extended EQ override inputs `_5` through `_11`.
- RX power control and calibration: `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, `RX_PWRUP_TIME_0`, `RX_PWRUP_TIME_1`, `RX_CTL`, `RX_STATUS`, and `RX_VCOCAL_*` control/time/status groups.
- RX test, CDR, and DPLL fields: `RX_LBERT_CTL`, `RX_LBERT_ERR`, `RX_CDR_CDR_CTL_0` through `_4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and DPLL frequency bounds.
- RX adaptation controls and status: `RX_ADPTCTL_ADPT_CFG_0` through `_12`, reset/adaptation controls, attenuation/VGA/CTLE/DFE status fields, DFE VDAC offsets, slicer controls, DCC offset fields, fast flags, and SSM configuration/final code registers.
- RX statistics/IQC fields: `RX_STAT_*` load/match/control/sample/count registers, `RX_IQC_CTL_RESET_ADJUST`, `RX_IQC_CTL_CONFIG`, and `RX_IQC_CTL_STAT`.
- RX analog transfer/override fields: `ANA_XF_RX_CTL_OVRD_OUT`, power overrides, signal-detect calibration, VCO overrides, RX calibration controls, VDAC/DAC controls, AFE trim and AFE overrides, scope/slicer controls, IQ controls, IQC bypass override, and the start of `ANA_XF_RX_ANA_IQC_BYPASS_ADJUST_CLK`.

## Encoded State

The macros describe register state for one C20 PHY CR0 lane instance. Most groups expose bitfields within 16-bit registers; masks use `L` suffixed hex constants such as `0x0001L`, `0x00F0L`, or `0xE000L`.

Important state classes visible in the chunk:

- Power-state programming for TX and RX across `P0`, `P0S`, `P1`, and `P2`, including analog reference generation, VCM hold, analog clock/reset/serial enables, digital clock/data enables, RX detection permission, boost permission, DCC enable, bleeder enables, word-clock enables, and corresponding RX DFE/adaptation enable bits.
- Power sequencing timing fields for TX/RX, including reference-generator, clock, VCM hold, reset, RX-detect, serial enable, bleeder, DFE, and calibration timing fields, plus several `FAST_*`, `SKIP_*`, and reserved fields.
- Override-value plus override-enable pairs for many analog and ASIC-facing signals. Examples include TX/RX power/control overrides, TX/RX equalization overrides, VCO overrides, DAC/DCC calibration ranges, AFE CTLE/VGA/attenuation fields, slicer controls, and IQ/IQC bypass controls.
- Status/counter state for TX/RX statistics, LBERT, clock alignment, DCC calibration, VCO calibration, CDR/DPLL, adaptation, DFE taps, and SSM final code reporting.
- Reserved fields are explicitly represented by generated `RESERVED_*__SHIFT` and `RESERVED_*_MASK` macros, so consumers can preserve or mask off unused bit ranges consistently when required.

## Control Flow

There is no executable control flow in this chunk. The effective control flow is indirect: other driver code will use these constants to build or decode register values. Typical use is expected to be:

1. Shift a field value by its `__SHIFT`.
2. Mask it with the corresponding `MASK`.
3. Merge it into a register value or extract it from a readback.

Hardware sequencing semantics are implied by field names rather than implemented here. For example, `*_PSTATE_*`, `*_PWRUP_TIME_*`, `*_OVRD_EN`, `*_CAL_EN`, `*_RESET`, `*_STATUS`, and `*_STAT_CNT_*` groups indicate that external DCN PHY initialization, power-management, calibration, training, and diagnostic flows depend on these constants.

## Dependencies

This chunk has no direct C dependencies beyond the preprocessor. Its real dependency is positional consistency with the generated register address header and with AMDGPU register access helpers that reference these symbols by exact name.

Likely external consumers include DCN link/PHY programming code that expects:

- The same register names to exist in companion offset/address headers.
- Field masks and shifts to match the hardware register specification for DCN 3.2.0.
- Macro names to remain stable across generated ASIC headers so shared helper macros can compose symbol names.

The chunk is also structurally dependent on adjacent chunks of the same oversized header because it starts and ends within register groups.

## Risks

- Boundary incompleteness: line 83488 begins after the `//C20_PHY_CR0_LANEX_DIG_ASIC_TX_ASIC_IN_2` group header and after at least some fields, while line 85883 stops before all masks for `C20_PHY_CR0_LANEX_DIG_ANA_XF_RX_ANA_IQC_BYPASS_ADJUST_CLK` are visible. Any per-file synthesis must join adjacent chunks before treating these two groups as complete.
- Generated constant drift: a wrong mask, shift, or field name would not fail locally in this header but could silently corrupt PHY register programming in runtime driver code.
- Reserved-field handling: because reserved masks are exported, callers may accidentally write reserved bits if they use broad masks or fail to preserve read-modify-write state.
- Width assumptions: masks are 16-bit-looking values with `long` suffixes; consumers must avoid truncation/sign mistakes if values are moved through narrower or differently typed helpers.
- Override-enable coupling: many value fields have adjacent `*_OVRD_EN` bits. Setting a value without its enable bit, or leaving an enable bit asserted with stale values, can produce confusing hardware state that this header cannot guard against.
- Repetition risk: P-state, TX/RX analog, DCC, and stat register groups repeat similar field layouts. Copy/paste use in consumers can compile while targeting the wrong state, lane, or direction.

## Unresolved Cross-Chunk References

- Previous chunk needed for the complete `C20_PHY_CR0_LANEX_DIG_ASIC_TX_ASIC_IN_2` group, including its group comment and earlier fields before `TX_POST_CURSOR`.
- Later chunk needed for the remainder of `C20_PHY_CR0_LANEX_DIG_ANA_XF_RX_ANA_IQC_BYPASS_ADJUST_CLK`, including any remaining mask definitions after `VAL_MASK`.
- Whole-file merge should connect these `C20_PHY_CR0_LANEX_DIG_*` field macros to the companion register offset definitions and to any replicated lane/channel macro families outside this slice.
- No local include guard or file-level generation metadata is visible in this chunk; those must be read from earlier/later file chunks for complete header-level analysis.
