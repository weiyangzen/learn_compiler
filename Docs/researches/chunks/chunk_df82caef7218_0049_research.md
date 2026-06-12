# Chunk Research: chunk_df82caef7218_0049

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 117516-119910

## Scope

This chunk is generated-style C preprocessor metadata for DCN 3.2.0 C20 PHY CR1 lane and raw-lane registers. It defines `__SHIFT` and `_MASK` constants for 16-bit register fields. There are no C functions, structs, enums, storage definitions, or runtime branches in this range; the "API" is the set of macro names consumed by register read/modify/write helpers elsewhere in the AMD DRM display PHY code.

The range starts inside `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX_ANA_CREG05` and ends inside `C20_PHY_CR1_RAWLANEX_DIG_TX_IRQ_CTL_LANE_XCVR_MODE_IRQ`, so both edge register definitions are incomplete in this chunk.

## API Surface

All exported identifiers are preprocessor macros following:

- `C20_PHY_CR1_<block>__<field>__SHIFT`
- `C20_PHY_CR1_<block>__<field>_MASK`

The visible register families are:

- Tail of TX analog CREG definitions: `LANEX_DIG_ANA_XF_TX_ANA_CREG05`, plus TX ANA override registers `TX_ANA_CREG0_OVRD` and `TX_ANA_CREG1_OVRD`.
- ASIC RX override and live ASIC RX interface registers: `LANEX_DIG_ASIC_RX_OVRD_IN_0..4`, `OVRD_SIGDET_IN`, `OVRD_VCO_IN`, `OVRD_EQ_IN_0..11`, `OVRD_OUT_0`, `ASIC_IN_0..3`, `CDR_VCO_ASIC_IN`, `EQ_ASIC_IN_0..2`, `ASIC_OUT_0`, and `OVRD_MISC`.
- RX power-control registers: `RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, power-up timing registers, `RX_CTL`, and `RX_STATUS`.
- RX VCO calibration/status registers: `RX_VCOCAL_RX_VCO_CAL_CTRL_0..2`, `RX_VCO_CAL_TIME_0..1`, and `RX_VCO_STAT_0..2`.
- RX CDR/DPLL/LBERT registers: `RX_LBERT_CTL`, `RX_LBERT_ERR`, `RX_CDR_CDR_CTL_0..4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and DPLL frequency bounds.
- RX adaptation and slicer/search-machine registers: `RX_ADPTCTL_ADPT_CFG_0..12`, `RST_ADPT_CFG`, status registers for ATT/VGA/CTLE/DFE taps, VDAC/IDAC offset controls, slicer controls, DCC offset controls, fast flags, and `SSM_*`.
- RX statistic/correlation registers: `RX_STAT_LD_VAL_*`, data masks, match controls, statistic controls, sample counters, stat counters, comparator-clock control, stop control, shadow count, and extended load values.
- RX IQ correction control: `RX_IQC_CTL_RESET_ADJUST`, `RX_IQC_CTL_CONFIG`, and `RX_IQC_CTL_STAT`.
- RX digital-to-analog/analog-to-digital crossbar registers: `ANA_XF_RX_CTL_OVRD_OUT`, power overrides, sigdet calibration, VCO overrides, calibration controls, DAC controls, AFE overrides, scope, slicer controls, IQ/IQC controls, loopback, sample-select, termination, status out/in, and RX analog CREG00 through CREG11 plus CREG override placeholders.
- Raw lane TX PCS/FW/IRQ registers: `RAWLANEX_DIG_TX_PCS_XF_*`, `RAWLANEX_DIG_TX_FW_XF_*`, and `RAWLANEX_DIG_TX_IRQ_CTL_*` mask/enable/status/clear registers through the first two fields of `LANE_XCVR_MODE_IRQ`.

## Control Flow

There is no executable control flow. The macros encode bitfield layout so other code can compose control flow externally, usually by:

1. Masking a register value with `<REGISTER>__<FIELD>_MASK`.
2. Shifting values by `<REGISTER>__<FIELD>__SHIFT`.
3. Performing MMIO register writes or read/modify/write operations against the corresponding register address macros defined in nearby generated headers.

Several visible macro groups imply hardware state-machine control even though no software flow is present here:

- RX power-state sequencing via `RX_PWRCTL_RX_PSTATE_*`, `RX_PWRUP_TIME_*`, and `RX_STATUS__RX_PWRSM_STATE`.
- RX VCO calibration flow via `RX_VCO_CAL_CTRL_*`, time constants, and `RX_VCO_STAT_*` completion/state bits.
- RX adaptation/search flow via `ADPT_CFG_*`, `START_ASM1`, reset/configuration bits, and `SSM_*` start/done/abort/FSM-state fields.
- RX statistics flow via load/start/stop, match controls, count enable bits, sample-count done bits, and frozen/shadow counters.
- TX raw-lane PCS/FW handshakes via request, ack, reset, pstate, rate, width, MPLL, and override-enable fields.
- TX IRQ flow via mask, enable, status, and clear one-bit register families.

## State and Register Semantics

The chunk describes mutable hardware state, not software state. Notable state classes:

- Override-value plus override-enable pairs are common. Examples include RX ASIC `RESET`, `REQ`, `PSTATE`, `RATE`, `WIDTH`, CDR, DCC, equalization, signal-detect, VCO, AFE, DFE, loopback, and TX PCS/FW controls. Consumers must set both value and enable fields intentionally.
- Power-state registers repeat nearly identical enable/reset fields for P0, P0S, P1, and P2: bleeder, AFE, clock regulator, div16.5 clock, clock, DCC, deserializer, CDR, VCO frequency/cal reset, continuous calibration, digital clock, DFE, and bypass-SLC.
- Status fields expose hardware FSM and calibration outcomes: power state, VCO FSM/cal-done/counter/frequency correctness, CDR gain values, LBERT error count/overflow, IQC FSM state, statistic sample/count done bits, and analog RX status outputs.
- Timing fields hold hardware wait durations for RX power-up, clock/DCC enable, VCO update, counter power-up, settle, and startup.
- Reserved fields are explicitly masked throughout. Callers should preserve or ignore reserved bits according to the register access convention; this chunk alone does not specify reset values or write-one behavior.

## Dependencies

This header fragment depends only on the C preprocessor and integer literal semantics. Practical use depends on other generated register headers and AMD display support code that provide:

- The base register address macros matching these field names.
- Helper macros/functions that combine `__SHIFT` and `_MASK` values for MMIO operations.
- ASIC-specific code that understands legal values for opaque fields such as rates, power states, DPLL gains, CTLE/VGA/DFE settings, VCO calibration values, and TX/RX handshake protocols.

The `L` suffix on masks makes the constants `long` integer literals. That is normal for these generated AMD headers but can matter if a consumer assumes a narrower unsigned type.

## Risks

- The chunk contains many hardware override-enable bits. Accidental use of an override macro without its paired enable, or leaving an enable asserted, can force PHY state away from firmware/hardware control.
- Several fields control resets, clocks, calibration starts, self-clear-disable behavior, IRQ clears, and power-state components. Misprogramming can stall link training, disable RX/TX paths, or hide interrupts.
- Repeated field layouts create copy/paste risk. One visible anomaly is `C20_PHY_CR1_LANEX_DIG_RX_PWRCTL_RX_PSTATE_P2__RX_P0_ANA_BLEEDER_EN` and its mask in the P2 register group; the field name uses `P0` while surrounding fields use `P2`. This may be generated from source data, but consumers should verify before relying on name symmetry.
- Reserved masks cover substantial portions of many registers. Bulk writes using full constants rather than masked updates can disturb reserved bits.
- Edge truncation means this chunk is not safe as a standalone definition inventory for `TX_ANA_CREG05` or `LANE_XCVR_MODE_IRQ`; adjacent chunks are needed.

## Unresolved Cross-Chunk References

- Lines before 117516 likely contain the comment header and earlier `__SHIFT` definitions for `C20_PHY_CR1_LANEX_DIG_ANA_XF_TX_ANA_CREG05`, including fields whose masks appear at 117522-117525.
- Lines after 119910 should contain the remaining masks for `C20_PHY_CR1_RAWLANEX_DIG_TX_IRQ_CTL_LANE_XCVR_MODE_IRQ` and likely further TX IRQ control registers.
- Register address definitions, reset/default values, legal enum-like field values, and helper usage sites are outside this chunk.
- Similar C20 PHY CR1 lane/raw-lane chunks before and after this one are needed to confirm naming consistency and whether repeated patterns such as P-state, IRQ, and override families continue across RX/TX blocks.
