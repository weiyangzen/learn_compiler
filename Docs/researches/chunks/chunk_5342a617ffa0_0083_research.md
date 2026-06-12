# Chunk Research: chunk_5342a617ffa0_0083

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 200079-202467

## Scope

This chunk is a generated AMD DCN 3.2.0 register shift/mask header segment. It contains no executable functions, structs, or inline control flow. Its API surface is a dense set of preprocessor constants of the form:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

The constants describe 16-bit register field positions and masks for `C20_PHY_CR4` digital PHY registers. The chunk begins in the middle of a lane2 RX adaptation register definition and ends in the middle of a lane3 RX power-state register definition.

## API Surface

The visible macros cover three major register families:

- `C20_PHY_CR4_LANE2_DIG_RX_*`: lane2 receiver adaptation, statistics, IQ calibration, and analog crossbar RX control/status fields.
- `C20_PHY_CR4_LANE3_DIG_ASIC_TX_*`, `C20_PHY_CR4_LANE3_DIG_TX_*`, and `C20_PHY_CR4_LANE3_DIG_ANA_XF_TX_*`: lane3 transmitter ASIC interface, power control, DCC, statistics, clock alignment, LBERT, FIFO, analog crossbar override/status, and analog configuration fields.
- `C20_PHY_CR4_LANE3_DIG_ASIC_RX_*` plus the start of `C20_PHY_CR4_LANE3_DIG_RX_PWRCTL_*`: lane3 receiver ASIC override/input/output, equalizer, signal-detect, VCO, and initial RX power-state fields.

Lane2 RX adaptation/register-control groups include:

- Error slicer and DFE bypass offsets: `ERROR_SLICER_ODD_LEVEL`, `ERROR_SLICER_EVEN_LEVEL`, `DFE_BYPASS_EVEN_VDAC_OFST`, `DFE_BYPASS_ODD_VDAC_OFST`.
- Adaptation reset/configuration: `ADPT_RESET`, `ADPT_CFG_10`, `ADPT_CFG_11`, `ADPT_CFG_12`.
- RX DCC offset overrides for phase/data/bypass, both differential and common-mode: `RX_DCC_PHASE_DIFF_IDAC_OFST`, `RX_DCC_PHASE_CM_IDAC_OFST`, `RX_DCC_DATA_DIFF_IDAC_OFST`, `RX_DCC_DATA_CM_IDAC_OFST`, `RX_DCC_BYPASS_DIFF_IDAC_OFST`, `RX_DCC_BYPASS_CM_IDAC_OFST`.
- Fast-settle control: `RX_FAST_FLAGS`.
- SSM configuration and result: `SSM_SSM_CFG_0` through `SSM_SSM_CFG_4`, `SSM_FINAL_CODE`.

Lane2 RX statistics and IQ calibration groups include:

- Load values, data masks, pattern match controls, sample counters, statistic counters, and statistic stop/control registers: `RX_STAT_LD_VAL_1`, `RX_STAT_DATA_MSK`, `RX_STAT_MATCH_CTL0` through `MATCH_CTL6`, `RX_STAT_STAT_CTL0` through `STAT_CTL2`, `RX_STAT_SMPL_CNT*`, `RX_STAT_STAT_CNT_*`, `RX_STAT_CAL_COMP_CLK_CTL`, `RX_STAT_STAT_STOP`, `RX_STAT_STAT_CNT_N_SHD`, `RX_STAT_LD_VAL_EXT_*`.
- IQ calibration controls/status: `RX_IQC_CTL_RESET_ADJUST`, `RX_IQC_CTL_CONFIG`, `RX_IQC_CTL_STAT`.

Lane2 analog RX crossbar groups include:

- Override outputs for control, power, VCO, AFE, DAC, termination, and CREG fields: `DIG_ANA_XF_RX_CTL_OVRD_OUT`, `PWR_OVRD_OUT_0`, `PWR_OVRD_OUT_1`, `VCO_OVRD_OUT_*`, `AFE_OVRD_IN_*`, `TERM_CODE_OVRD_OUT`, `TERM_CODE_CLK_OVRD_OUT`, `ANA_CREG00` through `ANA_CREG11`, and CREG override selectors.
- Calibration and signal-detect fields: `SIGDET_CAL_EN`, `SIGDET_HF_CAL`, `SIGDET_LF_CAL`, `CAL_0`, `CAL_1`, `DCC_CAL_DAC_CTRL_RANGE`.
- Runtime analog controls/status: `VDAC_RANGE_SEL`, `DAC_CTRL`, `ANA_RTRIM`, `SCOPE`, `SLICER_CTRL`, `ANA_IQ`, IQC bypass/data override/adjust clocks, loopback, AFE update enable, sampler selectors, `STAT_OUT_*`, and `STAT_IN_0`.

Lane3 TX ASIC and digital TX groups include:

- ASIC lane and TX override/input/output: `ASIC_LANE_OVRD_IN`, `ASIC_TX_OVRD_IN_0` through `ASIC_TX_OVRD_IN_5`, `ASIC_TX_OVRD_OUT`, `ASIC_LANE_ASIC_IN`, `ASIC_TX_ASIC_IN_0` through `ASIC_TX_ASIC_IN_3`, `ASIC_TX_ASIC_OUT`, and `ASIC_TX_OVRD_MISC`.
- Power-state and timing controls: `TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `TX_PWRUP_TIME_5`, `TX_CTL`, and `TX_STATUS`.
- DCC/statistics/debug datapaths: `TX_DCC_CTL_TX_DCC_DIFF_IDAC_OFST`, `TX_DCC_CTL_TX_DCC_CM_IDAC_OFST`, `TX_DCC_CTL_STAT`, `TX_STAT_*`, `TX_CLK_ALIGN_*`, `TX_LBERT_*`, `TX_LVL_CALC_STAT`, and `TX_FIFO_CTL`.

Lane3 analog TX crossbar groups include:

- TX analog override outputs: `ANA_XF_TX_OVRD_OUT_0` through `OVRD_OUT_3`.
- Termination and DCC controls: `TX_TERM_CODE_OVRD_OUT`, `TX_TERM_CODE_CLK_OVRD_OUT`, `ANA_DCC_EN`, `ANA_DCC_CONFIG`, `ANA_DCC_CAL_*`, and `ANA_DCC_CAL_DATA`.
- EQ/stat override and status fields: `STAT_EQ_OVRD_0` through `STAT_EQ_OVRD_4`, `STAT_OUT_0`, `STAT_OUT_1`, `STAT_EQ_OUT_0` through `STAT_EQ_OUT_4`, and `STAT_IN_0`.
- TX analog CREG fields: `ANA_CREG00` through `ANA_CREG05`, plus CREG override selectors.

Lane3 RX ASIC groups include:

- RX override input registers: `ASIC_RX_OVRD_IN_0` through `ASIC_RX_OVRD_IN_4`, `OVRD_SIGDET_IN`, `OVRD_VCO_IN`, `OVRD_EQ_IN_0` through `OVRD_EQ_IN_11`, and `OVRD_MISC`.
- RX override output: `ASIC_RX_OVRD_OUT_0`.
- RX ASIC input/output registers: `ASIC_RX_ASIC_IN_0` through `ASIC_RX_ASIC_IN_3`, `ASIC_RX_CDR_VCO_ASIC_IN`, `ASIC_RX_EQ_ASIC_IN_0` through `EQ_ASIC_IN_2`, and `ASIC_RX_ASIC_OUT_0`.
- RX power-state register start: `DIG_RX_PWRCTL_RX_PSTATE_P0` begins at the end of the chunk with only the first four shift macros visible.

## Control Flow

There is no runtime control flow in this chunk. Compile-time control is entirely through macro expansion by consumers. Driver code can combine these `SHIFT` and `MASK` constants with register access helpers to pack, update, extract, or validate bitfields.

The implied hardware control sequencing is visible through field naming:

- `*_OVRD_EN` fields gate whether adjacent override value fields are driven into ASIC/analog PHY paths.
- `RESET`, `REQ`, `ACK`, `VALID`, `ADAPT_STS`, `START_SSM`, `SSM_DONE`, `ABORTED_*`, and `FSM_STATE` fields indicate handshake/status flows controlled elsewhere.
- Power-state groups encode separate lane3 TX state programming for `P0`, `P0S`, `P1`, and `P2`, plus power-up timing registers.
- Statistic groups expose pattern match, sample-count, counter-enable, freeze, stop, and status-done fields; actual start/stop polling logic is outside this chunk.

## State

The state represented here is hardware register state, not C memory state. Important state categories include:

- RX adaptation state: slicer levels, DFE offsets, CTLE/DFE saturation bounds, RX DCC offsets, SSM configuration, SSM final DAC code, and adaptation/reset flags.
- RX statistics state: data/pattern masks, statistic counter enables, counter values, sample-counter done bits, clock controls, and freeze/stop controls.
- Analog RX state: power enables, calibration enables/results, signal-detect settings, VCO controls, AFE/DAC/rtrim configuration, IQ and IQC control, loopback, sampler selection, termination codes, and analog status/CREG fields.
- Lane3 TX state: lane/PHY request and mode fields, TX power-state enable fields, serializer/divider/timing controls, voltage swing/pre-emphasis/equalization overrides, DCC calibration, LBERT pattern state, FIFO status, and TX analog CREG/status fields.
- Lane3 RX state: reset/invert/data enable/request/low-power/rate/width fields, signal-detect thresholds, VCO/CDR controls, DCC controls, equalizer tap and analog front-end settings, override-enable gates, handshake outputs, and initial RX power-state enable bits.

Most masks are 16-bit wide or subfields within 16 bits, with `RESERVED_*` fields frequently occupying unused upper bits. Field names that end in `_MASK` and constants ending in `L` indicate integer literal masks intended for bitwise operations in C preprocessor expressions.

## Dependencies

This header segment depends on external consumers to provide:

- Register address definitions, likely from the corresponding DCN 3.2.0 offset/address header, since this file only supplies field shifts and masks.
- Register access macros/helpers that understand the naming convention and pair `<REGISTER>__<FIELD>__SHIFT` with `<REGISTER>__<FIELD>_MASK`.
- Correct lane selection and register-bank addressing. The chunk mixes lane2 RX definitions with lane3 TX/RX definitions, so callers must use matching lane addresses and field masks.
- Hardware documentation or generated-source provenance for reserved fields and electrical semantics. The header only exposes field widths/positions, not legal value ranges beyond mask width.

## Risks

- The chunk starts at line 200079 with only `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_DFE_ERROR_ODD_VDAC_OFST__RESERVED_15_8_MASK`; the earlier field shift/value mask definitions for that register are outside this chunk. A merged report must recover the full register definition from the prior chunk.
- The chunk ends at line 202467 after four `SHIFT` macros for `C20_PHY_CR4_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P0`; its remaining shifts and masks are outside this chunk. Consumers need the following chunk to see the complete register field map.
- Many fields are override pairs, for example value plus `*_OVRD_EN`. Setting a value without its enable bit, or setting an enable bit with an unintended stale value, can produce confusing hardware behavior.
- Lane2 and lane3 names are highly repetitive. Copy/paste or generated-name mistakes can silently target the wrong lane or TX/RX path if paired with an address macro from another lane.
- Reserved masks are present as normal constants. Driver code should avoid treating reserved fields as writable API surface unless a hardware sequence explicitly requires it.
- Some apparent typos or generated naming quirks are part of the exported macro API, such as `NUN_BIN_STEPS`; consumers must use the exact generated names.
- The macros encode widths but not signedness or encoding semantics. Fields such as DFE tap offsets, VDAC offsets, CDR/VCO config, EQ levels, and power-state controls require external interpretation before writing arbitrary numeric values.

## Unresolved Cross-Chunk References

- Prior chunk needed: full definition of `C20_PHY_CR4_LANE2_DIG_RX_ADPTCTL_DFE_ERROR_ODD_VDAC_OFST`, because this chunk only shows the trailing reserved mask.
- Following chunk needed: full definition of `C20_PHY_CR4_LANE3_DIG_RX_PWRCTL_RX_PSTATE_P0`, because this chunk only shows the initial shift macros for `RX_P0_ANA_BLEEDER_EN`, `RX_P0_ANA_AFE_EN`, `RX_P0_ANA_CLK_VREG_EN`, and `RX_P0_ANA_DIV16P5_CLK_EN`.
- Adjacent chunks likely contain surrounding lane2 RX adaptation fields before line 200079 and the rest of lane3 RX power-control, RX DCC/statistics, and analog RX definitions after line 202467.
- Cross-file consumers are not visible in this chunk; usages of these macros should be traced in AMD DCN PHY/link training, power-management, and diagnostic code to determine which fields are actively used versus generated but unused.
