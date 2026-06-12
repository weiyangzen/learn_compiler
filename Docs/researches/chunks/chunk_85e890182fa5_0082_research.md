# Chunk Research: chunk_85e890182fa5_0082

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 197700-200078

## Scope

This chunk is part of a generated AMD DCN 3.2 register shift/mask header. It contains C preprocessor macros only: no functions, types, storage, or executable control flow are declared here. The visible API surface is the set of `#define` constants named as:

`<register>__<field>__SHIFT` and `<register>__<field>_MASK`

The chunk starts in the middle of the `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_AFE_OVRD_IN_0` register block and ends in the `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_DFE_ERROR_ODD_VDAC_OFST` block. The next register block, `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_ERROR_SLICER_ODD_LEVEL`, begins after this chunk.

## API And Register Groups

The macros provide bit positions and masks for 16-bit C20 PHY CR4 lane registers. They are consumed by register access helpers elsewhere in the AMDGPU/DC codebase to compose field values, extract fields from hardware reads, and avoid hard-coded bit constants.

Visible lane1 coverage is a tail portion of RX analog-interface definitions:

- `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_AFE_OVRD_IN_0` through `_IN_2`: AFE attenuation, VGA gain, rate, CTLE pole/boost, bias, VCM adjust, IQ, and CTLE zero override fields.
- RX scope, slicer, IQC bypass/data override and adjust clock registers.
- RX analog DAC/calibration controls, loopback controls, AFE update enable, sample select controls, termination override outputs, and RX status input/output fields.
- RX analog CREG00-CREG11 and CREG override masks for lower-level analog configuration, measurement, override, power, sampling, termination, VCO/VREG, ATB, and calibration fields.

Visible lane2 coverage is much broader and begins at a lane boundary:

- `DIG_ASIC_LANE_*`, `DIG_ASIC_TX_*`, and `DIG_ASIC_RX_*`: lane, TX, and RX ASIC-facing inputs/outputs plus override inputs/outputs. These include reset, invert, data enable, request, low-power, pstate, rate, width, loopback, flyover, DFE bypass, CDR, VCO, signal detect, and EQ override fields.
- `DIG_TX_PWRCTL_*`: TX pstate P0/P0S/P1/P2 programming, power-up timing, TX control, and TX status fields.
- `DIG_TX_DCC_CTL_*`, `DIG_TX_STAT_*`, `DIG_TX_CLK_ALIGN_*`, `DIG_TX_LBERT_*`, `DIG_TX_LVL_CALC_STAT`, and `DIG_TX_FIFO_CTL`: TX DCC calibration/status, statistic counters, clock alignment, loopback BERT, level calculation, and FIFO controls.
- `DIG_ANA_XF_TX_*`: TX analog-interface override/status fields for clocks, PLLs, reset, serial/data enable, VCM hold, VREG, data rate, RX detect, reference selection, VBOOST, word clock, misc signals, termination, DCC calibration, EQ override, EQ status, and TX analog CREG00-CREG05/override registers.
- `DIG_RX_PWRCTL_*`, `DIG_RX_VCOCAL_*`, `DIG_RX_LBERT_*`, `DIG_RX_CDR_*`, `DIG_RX_DPLL_*`, and `DIG_RX_ADPTCTL_*`: RX pstate programming, VCO calibration control/status/timing, loopback BERT, CDR control/status, DPLL frequency bounds, adaptation configuration, adaptation reset, adaptation status, DFE status, slicer control, and DFE error/VDAC offset fields.

## Control Flow

There is no runtime control flow in this chunk. The only structure is the generated grouping pattern:

1. A comment names a hardware register.
2. One or more `__SHIFT` macros define field offsets.
3. Matching `MASK` macros define bit masks for the same fields.

Any runtime behavior is deferred to code that includes this header and uses these constants in register read/modify/write paths.

## State Model

The chunk does not allocate software state. It describes hardware state fields, mostly 16-bit register layouts. The state exposed by these masks includes:

- Override value and override-enable pairs for TX/RX clocks, reset, data enable, request, pstate, rate, width, EQ, DCC, termination, CDR, signal detect, AFE, CTLE, VGA, DFE taps, and VREG behavior.
- Status fields such as TX/RX acknowledge, calibration status, adaptation status, pstate state, DCC FSM state, VCO calibration done/failed flags, CDR status, DPLL frequency values, BERT error counters, and adaptation done/status codes.
- Calibration and measurement state for RX/TX VCO, DCC, DAC, VDAC offsets, slicer controls, ATB measurement muxing, and analog CREG configuration.
- Power-state timing fields for TX and RX pstate and power-up sequencing.

Reserved fields are included as masks in many registers. Callers should avoid treating reserved masks as stable control bits unless the underlying hardware documentation explicitly permits it.

## Dependencies And Integration

This header depends only on the C preprocessor. The practical integration dependency is naming consistency with companion generated address headers and with register access macros used by the AMDGPU DCN driver. Field macros here are useful only when paired with the corresponding register offset definitions and accessors elsewhere.

The lane/register prefixes indicate this is one slice of a larger repeated C20 PHY CR4 register set. Lane2 TX/RX definitions visible here are likely mirrored by lane0, lane1, lane3, and related PHY/CR groups in adjacent chunks.

## Risks

- The file is generated-style data. Manual edits are high risk because a one-bit shift or mask error can corrupt hardware programming while still compiling cleanly.
- The chunk starts mid-block at `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_AFE_OVRD_IN_0`; its first visible lines are masks whose matching shifts are in the previous chunk. A merge must preserve that partial-block context.
- The chunk ends mid-register sequence after `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_DFE_ERROR_ODD_VDAC_OFST`; additional ADPTCTL slicer/bypass level blocks continue in the next chunk.
- Several fields are override-enable pairs. Incorrect pairing of a value mask with the wrong override-enable bit would produce subtle PHY behavior differences.
- The macros use `0x...L` constants. Any consumer assuming a narrower type or signed interpretation should mask before shifting and writing.
- Reserved masks are present and could be accidentally used by broad write paths if callers fail to preserve reserved bits during read/modify/write.

## Unresolved Cross-Chunk References

- Previous chunk: completes the start of `C20_PHY_CR4_LANE1_DIG_ANA_XF_RX_AFE_OVRD_IN_0`, including the comment and `__SHIFT` definitions before the visible mask definitions at line 197700.
- Previous chunks likely define the earlier lane1 RX/TX and lane0/lane1 register families that establish the repeated generation pattern.
- Next chunk: continues lane2 RX ADPTCTL definitions after `DFE_ERROR_ODD_VDAC_OFST`, beginning with `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_ERROR_SLICER_ODD_LEVEL`.
- Companion address/register-definition headers are not visible in this chunk, so exact register offsets and accessor call sites remain unresolved here.
