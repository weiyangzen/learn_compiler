# Chunk Research: chunk_254b28a29892_0036

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 86342-88724

## Scope

This chunk is a generated register shift/mask section for the AMD DCN 4.1.0 `DPCSSYS_CR1` register namespace. It contains C preprocessor macros only: each register block is introduced by a `//REGISTER_NAME` comment and followed by `#define` entries for field `__SHIFT` values and field `_MASK` constants. There are no functions, data structures, executable statements, includes, or local helper APIs in this range.

The chunk starts at `DPCSSYS_CR1_SUP_DIG_RTUNE_TX_CAL_CODE` immediately after the preceding RTUNE configuration counter definitions, and ends at `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_ADPT_RESET`. The next block, `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_DAC_CTRL_SEL_1`, begins after this line range.

## APIs and Register Macro Surface

The public API exposed by this chunk is the macro naming contract consumed by DCN register access code:

- `DPCSSYS_CR1_<block>__<field>__SHIFT` gives the field bit offset.
- `DPCSSYS_CR1_<block>__<field>_MASK` gives the field mask, mostly 16-bit values with an `L` suffix.
- Reserved fields are explicitly represented, for example `RESERVED_15_10_MASK`, so generated field tables preserve the full register layout.

Major register families in this chunk:

- Supervisor digital/analog controls: RTUNE TX calibration code, MPLLA/MPLLB analog override outputs, RTUNE override/status, bandgap/reference regulator override, and MPLLA/MPLLB PMIX override controls.
- Lane 0 digital ASIC/TX controls: lane loopback and ACJTAG controls, TX override inputs/outputs, selected ASIC input/output mirrors, TX power state definitions, TX power-up timing, TX DCC bank/DAC access, TX clock alignment, TX LBERT, RX statistic/counter configuration, and TX analog override/status fields.
- Lane 0 analog TX controls: measurement override, power override, alternate bus, ATB measurement selects, DCC DAC, term code controls, clock overrides, TX misc controls, mux select, VREG control, and reserved/NC register fields.
- Lane 1 digital ASIC controls: lane loopback, TX override inputs/outputs, RX override inputs, RX EQ override inputs, ASIC input/output mirrors, CDR/VCO input mirrors, OCLA, and lane/master clock synchronization fields.
- Lane 1 TX controls: TX power state P0/P0S/P1/P2, power-up timings, DCC bank/DAC access, TX clock alignment, and TX LBERT.
- Lane 1 RX controls: RX power state P0/P0S/P1/P2, RX power-up timings, VCO calibration controls/status, XAUI comma mask, RX LBERT, CDR controls/status, DPLL frequency/bounds, adaptation configuration, adaptation reset, and adaptation status/readback fields through DFE/error slicer level fields.

Representative state-bearing field groups include:

- PLL and reference controls: `MPLLA_*`, `MPLLB_*`, `RTUNE_*`, `BG_*`, `REF_VREG_*`, `PMIX_*`.
- TX electrical controls: `TX_MAIN_CURSOR`, `TX_PRE_CURSOR`, `TX_POST_CURSOR`, `TX_*_PSTATE_*`, `TX_DCC_*`, `TERM_CODE_*`, `VREG_*`, `RBOOST`, `IBOOST`, `DCC_BYP_AC_CAP`, and clock/word-clock override enables.
- RX link and adaptation controls: `RX_*_PSTATE_*`, `RX_REF_LD_VAL`, `RX_VCO_LD_VAL`, `CDR_*`, `ALIGN_EN`, `ADAPT_*`, `CTLE_*`, `VGA_*`, `ATT_*`, `DFE*`, slicer control, and status `ASM1_DONE` bits.
- Test/debug controls: loopback (`LANE_TX2RX_SER_LB`, `LANE_RX2TX_PAR_LB`), LBERT, ATB measurement selects, OCLA, statistic counters, and pattern match controls.

## Control Flow

There is no runtime control flow in this chunk. Control flow is implicit in how driver code will use these macros:

- Callers combine a register address macro from another header with these shift/mask macros to read, write, or update individual bitfields.
- Override-enable fields, typically named `*_OVRD_EN` or similar, gate whether companion value fields take effect.
- Request/acknowledge fields such as `REQ`, `ACK`, `CTRL_UPD`, `RANGE_UPD`, `TX_ACK`, `DETRX_RESULT`, and `SMPL_CNT1_DONE` imply hardware handshakes, but this header only defines the bit positions.
- P-state and timing fields define data used by hardware state machines for TX/RX power sequencing; sequencing logic is outside this file.

## State and Data Model

The state model is a flat register-field map. Most registers are 16-bit logical layouts represented by non-overlapping masks. Fields range from single-bit enables to multi-bit numeric configuration values:

- Single-bit boolean controls and status flags use masks such as `0x0001L`, `0x0100L`, or `0x8000L`.
- Packed values use contiguous masks such as `0x003FL`, `0x07C0L`, `0x1FFFL`, or `0x7FFFL`.
- Some logical values are split across registers, for example `TX_VCM_HOLD_TIME_14_0` plus `TX_VCM_HOLD_TIME_17_15`, and `TX_VBOOST_DIS_TIME_12_0` plus `TX_VBOOST_DIS_TIME_13`.
- Lane 0 and lane 1 repeat many TX register layouts, but lane 1 includes substantially more RX-side and adaptation controls in this chunk.

Because this is generated register metadata, the macros themselves do not hold mutable state. Mutable state lives in the hardware registers accessed through these field definitions.

## Dependencies

Direct dependencies visible in this chunk are limited to the C preprocessor and the surrounding AMDGPU/DCN register access pattern. The macros depend on register address definitions and accessor helpers elsewhere in the driver, likely in paired `*_offset.h` headers and DCN code that uses `REG_GET`, `REG_SET`, `REG_UPDATE`, or generated register field tables.

Semantic dependencies not defined here:

- Hardware register addresses for every `DPCSSYS_CR1_*` block.
- Meaning of enumerated field values such as rates, widths, p-states, CDR modes, CTLE/VGA/DFE adaptation thresholds, PMIX selections, and LBERT modes.
- Higher-level lane ownership rules, especially fields that reference master/other lane clock synchronization.
- Hardware timing units for power-up, calibration, reset, settle, and sample-count fields.

## Risks and Edge Cases

- This is generated hardware ABI data. A wrong shift or mask can silently program the wrong bits and affect display PHY behavior, link training, calibration, clocking, or power sequencing.
- Many registers pair a value bit with an override-enable bit. Driver code that writes a value without asserting the matching override enable may have no effect; code that leaves override enables asserted can force hardware away from normal sequencer control.
- Reserved and NC fields are exposed as masks. Callers should avoid writing non-reset values into reserved fields unless the hardware specification requires it.
- Repeated lane layouts invite copy/paste mistakes between `LANE0` and `LANE1` names. The chunk includes both lane 0 and lane 1 blocks, but not always the same RX/TX coverage for each lane in this range.
- Multi-register fields require correct recomposition. For example, split timing fields and high/low pattern fields can be corrupted if only one half is updated.
- Status fields such as adaptation `ASM1_DONE`, statistic `SMPL_CNT1_DONE`, CDR/VCO status, and DCC DAC `ACK` likely require polling or clear semantics outside this header; misuse can lead to timeouts or stale reads.
- Some names appear typo-preserved from generated sources, such as `SHIFT_MASTER_LANE_ORVD_EN`; consumers must use the exact macro spelling.

## Unresolved Cross-Chunk References

- The preceding chunk defines earlier supervisor RTUNE registers such as `DPCSSYS_CR1_SUP_DIG_RTUNE_CONFIG_CNT0` and `CNT1`, which are adjacent to this chunk's `RTUNE_TX_CAL_CODE`.
- The following chunk continues lane 1 RX adaptation with DAC control select registers beginning at `DPCSSYS_CR1_LANE1_DIG_RX_ADPTCTL_DAC_CTRL_SEL_1`.
- Register address definitions, reset values, and any register list structures are outside this chunk.
- Lane 0 RX power/adaptation definitions may be in earlier or later chunks; this chunk only shows lane 0 RX statistic controls and lane 1 RX power/adaptation controls.
- Runtime usage sites in the AMD display driver are not visible here, so exact call paths and sequencing constraints must be resolved from driver source files that program `DPCSSYS_CR1` PHY registers.
