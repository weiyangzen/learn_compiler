# Chunk Research: chunk_e4aded4fc1ff_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_0_sh_mask.h`
Line range: 26294-28651

## Scope

This chunk is a middle slice of the generated DPCS 4.2.0 shift/mask header for AMDGPU DisplayPort/PHY control registers. It contains C preprocessor `#define` constants only: no functions, structs, enums, declarations, executable statements, include directives, or include-guard boundaries are visible in the requested range.

The range covers the tail of `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`, the rest of many lane 0 TX/digital/analog register field definitions, and a large lane 1 section covering ASIC override, TX power control, RX power/calibration/CDR/adaptation/statistics, MPHY RX, and early analog TX definitions. The chunk starts inside a register definition and ends inside another register definition, so it is not a standalone syntactic or semantic unit of the generated header.

There are 2,138 visible `#define` lines and 220 register comment headers in this range. Each register field normally has paired `__SHIFT` and `_MASK` macros, but the boundary truncation means the first and last visible registers are incomplete within this chunk.

## APIs And Data Defined

The public API surface is the generated macro namespace:

- `DPCSSYS_CR1_LANE<lane>_<block>_<register>__<field>__SHIFT` gives the bit position of a hardware register field.
- `DPCSSYS_CR1_LANE<lane>_<block>_<register>__<field>_MASK` gives the field mask, almost always within a 16-bit register value such as `0x00008000L`.
- Reserved fields are also defined, for example `RESERVED_15_15`, `RESERVED_15_2`, or `RESERVED`, preserving complete bit coverage for generated register descriptions.

Major visible lane 0 macro families:

- ASIC TX override/input/output fields: `DIG_ASIC_TX_OVRD_IN_1` tail, `TX_OVRD_IN_2` through `TX_OVRD_IN_5`, `TX_OVRD_OUT`, `TX_OVRD_OUT_1`, `TX_ASIC_IN_0` through `TX_ASIC_IN_2`, and `TX_ASIC_OUT`. Fields cover TX cursor settings, pre/post cursor, HDMI mode, clock readiness, reset, RX detect request/result, polarity invert, low-power disable, MPHY mode, repeater/master-lane coordination, and acknowledgements.
- ASIC RX output and lane loopback fields: `DIG_ASIC_RX_OVRD_OUT_0`, `DIG_ASIC_RX_ASIC_OUT_0`, and `DIG_ASIC_LANE_ASIC_IN`.
- TX power control: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_5`, and DCC DAC bank/control/address registers. These define per-state requests, waits, abort control, PLL/clock/serialization enables, data rate/width, power-up timing, and DCC DAC access fields.
- TX clock alignment and LBERT: `DIG_TX_CLK_ALIGN_TX_CTL_0` and `DIG_TX_LBERT_CTL`.
- RX statistics: `DIG_RX_STAT_LD_VAL_1`, `DATA_MSK`, `MATCH_CTL0` through `MATCH_CTL5`, `STAT_CTL0` through `STAT_CTL2`, `SMPL_CNT1`, `STAT_CNT_0` through `STAT_CNT_6`, `CAL_COMP_CLK_CTL`, and `STAT_STOP`.
- Digital-to-analog TX override/status: `DIG_ANA_TX_OVRD_OUT`, TX termination-code override/clock, EQ override registers `OUT_0` through `OUT_5`, `DIG_ANA_STATUS_0`, TX DCC DAC override registers, and `DIG_ANA_TX_OVRD_OUT_2`.
- Analog TX register fields: `ANA_TX_OVRD_MEAS`, `ANA_TX_PWR_OVRD`, `ANA_TX_ALT_BUS`, `ANA_TX_ATB1`, `ANA_TX_ATB2`, `ANA_TX_DCC_DAC`, `ANA_TX_DCC_CTRL1`, `ANA_TX_TERM_CODE`, `ANA_TX_TERM_CODE_CTRL`, `ANA_TX_OVRD_CLK`, `ANA_TX_MISC1`, `MISC2`, `MISC3`, and reserved registers.

Major visible lane 1 macro families:

- ASIC lane/TX override/input/output fields: `DIG_ASIC_LANE_OVRD_IN`, `TX_OVRD_IN_0` through `TX_OVRD_IN_5`, `TX_OVRD_OUT`, `TX_OVRD_OUT_1`, `LANE_ASIC_IN`, `TX_ASIC_IN_0` through `TX_ASIC_IN_2`, `TX_ASIC_OUT`, and `OCLA`.
- ASIC RX override/input/output fields: `RX_OVRD_IN_0` through `RX_OVRD_IN_6`, `RX_OVRD_EQ_IN_0` and `_1`, `RX_OVRD_OUT_0`, `RX_ASIC_IN_0` and `_1`, `RX_EQ_ASIC_IN_0` and `_1`, `RX_CDR_VCO_ASIC_IN_0` and `_1`, and `RX_ASIC_OUT_0`. These cover RX resets, request/ack handshakes, termination and squelch controls, detect thresholds, adaptation status/control, VCO/CDR control inputs, and EQ-related settings.
- TX power control mirrors the lane 0 `DIG_TX_PWRCTL_*` layout for lane 1.
- RX power control: `DIG_RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- RX VCO calibration and CDR/DPLL: `DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` and `_1`, `RX_VCO_STAT_0` through `_2`, `DIG_RX_CDR_CDR_CTL_0` through `_4`, `DIG_RX_CDR_STAT`, `DIG_RX_DPLL_FREQ`, and DPLL frequency bounds.
- RX adaptation control and status: `DIG_RX_ADPTCTL_ADPT_CFG_0` through `_9`, `RST_ADPT_CFG`, ATT/VGA/CTLE/DFE tap status, slicer and VDAC offset controls, adaptation reset, DAC control selectors, and CR bank address/data.
- RX statistics mirror the lane 0 statistics block, followed by MPHY RX PWM/termination/stable-count registers.
- Early lane 1 digital analog TX definitions: `DIG_ANA_TX_OVRD_OUT`, termination-code override/clock, and the beginning of `DIG_ANA_TX_EQ_OVRD_OUT_0`.

## Control Flow

This chunk has no runtime control flow. It participates in control flow only through compile-time constants consumed by driver code.

Typical consumption is:

1. A C source file includes the DPCS offset header plus this shift/mask header for ASIC version 4.2.0.
2. Register-access helper macros paste a symbolic register and field name into the generated `__SHIFT` and `_MASK` macro names.
3. Callers use those constants to compose read-modify-write values for MMIO registers, commonly by masking a current value, shifting a desired field value, and writing the updated register.
4. Hardware state machines then react to programmed fields such as override enables, pstate requests, resets, calibration starts, adaptation controls, or status counter enables.

The visible macros therefore influence control flow indirectly: wrong mask/shift constants can make callers set the wrong bit, fail to set an override-enable bit, misread a status bit, or poll a field that never changes.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layouts for hardware state controlled elsewhere.

Hardware state represented by this chunk includes:

- Per-lane TX override state: enable/disable, reset, clock-ready override, data enable, RX detect request, low-power disable, HDMI/MPHY modes, polarity invert, main/pre/post cursor values, async drive settings, and VREG driver bypass.
- Per-lane handshake/status state: TX acknowledgement, detect-RX result, RX acknowledgement, valid/adaptation status, squelch/weakkeep output, OCLA fields, and LBERT error/status counters.
- Power state programming: TX and RX pstate control fields, wait/abort behavior, PMA and PLL enables, data rate/width, and pstate power-up timing.
- Calibration and analog state: DCC DAC addressing/data/control, VCO calibration control/status/timing, CDR and DPLL frequency tracking, analog TX override, termination code, EQ leg controls, TX measurement/power override, ATB routing, and reserved analog TX fields.
- RX adaptation and statistics state: adaptation configuration, DFE/CTLE/VGA/ATT status fields, slicer and VDAC offsets, pattern-match masks, sample counters, statistic counter enables, valid-loss clear/control, and statistic stop.

Most masks are 16-bit-wide register masks with `L` suffix literals. Some fields are multi-bit packed values, such as cursor levels, pstate/rate/width fields, VCO frequency tune, DCC DAC codes, statistic counts, and adaptation status/tap values. Single-bit fields often appear in value/override-enable pairs, so consumers usually need to program both the field and its corresponding `*_OVRD_EN` bit.

## Dependencies

- This header depends on consumers using the exact generated macro names. Token-pasting register helper macros in AMDGPU display/DPCS code are likely to reference field names rather than raw literals.
- The matching generated offset header for DPCS 4.2.0 is required to turn these field definitions into actual MMIO accesses. This chunk supplies bit positions and masks, not register addresses.
- The semantic meaning of fields depends on the DPCS/PHY hardware specification and the generator database for ASIC register maps. The comments and macro names expose intent, but not reset values, access type, timing constraints, or side effects.
- Lane 0 and lane 1 blocks are structurally related. Some lane 1 RX-specific blocks have no visible lane 0 counterpart in this chunk because earlier or later chunks contain different portions of the full header.
- Driver code that programs link training, PHY power state transitions, RX adaptation, CDR/VCO calibration, DCC DAC calibration, LBERT tests, and debug/statistics counters is outside this chunk.

## Risks And Invariants

- Generated-register fidelity is the primary invariant. Any changed numeric shift or mask can silently program the wrong hardware bits while still compiling cleanly.
- Field mask and shift pairs must remain synchronized. For example, a six-bit cursor mask must match its shift position, and a one-bit override-enable mask must match the adjacent enable field.
- Many controls are value/override-enable pairs. Updating only the value mask or only the override-enable mask can leave software writes ineffective or unexpectedly force hardware behavior.
- Reserved masks should not be treated as safe scratch fields. Their presence describes bit coverage, not supported software ownership.
- Lane prefixes are part of the hardware identity. Accidentally substituting a lane 0 macro for a lane 1 macro, or vice versa, can target an equivalent-looking field on the wrong physical lane.
- Repeated pstate, counter, pattern-match, and calibration register shapes are intentionally similar. Automated duplicate detection must account for lane/register repetition and should not assume repeated masks indicate copy/paste mistakes.
- This requested range starts after the initial shifts for `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1` and ends before the final mask for `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0`; chunk-local completeness checks must account for those boundary splits.
- Some names contain generated spelling quirks, such as `ORVD` in `SHIFT_MASTER_LANE_ORVD_EN`. Consumers may depend on the exact misspelled token, so cleanup renames would be source-incompatible.

## Unresolved Cross-Chunk References

- Lines 26284-26293 immediately before this chunk contain the comment header and initial `__SHIFT` macros for `DPCSSYS_CR1_LANE0_DIG_ASIC_TX_OVRD_IN_1`; this chunk only contains the last two shifts and all visible masks for that register.
- Line 28652 immediately after this chunk contains `DPCSSYS_CR1_LANE1_DIG_ANA_TX_EQ_OVRD_OUT_0__TX_EQ_OVRD_EN_MASK`, completing the register that begins at line 28646.
- Subsequent chunks contain the rest of lane 1 analog TX EQ override registers and any later lane/register groups, plus the eventual end of the generated header.
- Earlier chunks contain preceding lane 0 ASIC TX override definitions and likely the full context for lane 0 RX blocks not visible here.
- The offset header, base-address data, and MMIO helper code needed to map these masks/shifts to concrete register reads and writes are outside this chunk.
- Reset values, read/write permissions, self-clearing behavior, hardware sequencing requirements, and timing constraints are not visible in this generated mask header and must be recovered from hardware documentation or consuming driver code.
