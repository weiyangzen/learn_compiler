# Chunk Research: chunk_1c506042e769_0039

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 93218-95604

## Scope

This chunk is part of the generated AMD DCN 3.2 register shift/mask header. It contains preprocessor constants only: no functions, structs, enums, runtime branches, or storage definitions. The visible API is a large set of `#define` symbols named as:

`<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`

The constants describe bit positions and masks for 16-bit C20 PHY CR1 lane registers, mostly lane 0 transmit/receive analog and ASIC-facing RX control/status registers, then the beginning of lane 1 ASIC transmit register fields.

## API Surface

The chunk exports 2174 visible `#define` entries across 214 register groups. Register group comments (`//C20_PHY_...`) act as the only local structure.

Major visible groups:

- `C20_PHY_CR1_LANE0_DIG_ANA_XF_TX_STAT_EQ_OUT_*`, `TX_STAT_IN_0`, and `TX_ANA_CREG*`: lane 0 analog TX status, equalization status, and analog control fields.
- `C20_PHY_CR1_LANE0_DIG_ASIC_RX_OVRD_*`, `RX_ASIC_IN_*`, `RX_ASIC_OUT_*`, and related EQ/VCO/SIGDET override groups: lane 0 RX override and ASIC interface fields.
- `C20_PHY_CR1_LANE0_DIG_RX_PWRCTL_*`: lane 0 RX power-state and power-control fields for P0/P0S/P1/P2, power-up timing, control, and status.
- `C20_PHY_CR1_LANE0_DIG_RX_VCOCAL_*`: lane 0 RX VCO calibration controls, timing, and status.
- `C20_PHY_CR1_LANE0_DIG_RX_CDR_*`, `RX_DPLL_*`, and `RX_LBERT_*`: CDR, DPLL frequency/bounds, and loopback BERT controls/status.
- `C20_PHY_CR1_LANE0_DIG_RX_ADPTCTL_*`: adaptation configuration/status fields, DFE tap/status fields, slicer offsets, DCC offset controls, fast flags, reset, and SSM configuration/final-code fields.
- `C20_PHY_CR1_LANE0_DIG_RX_STAT_*`: programmable match/statistic load, mask, match-control, statistic-control, sample count, stat count, shadow count, and stop controls.
- `C20_PHY_CR1_LANE0_DIG_RX_IQC_*`: IQ calibration reset, config, and status fields.
- `C20_PHY_CR1_LANE0_DIG_ANA_XF_RX_*`: lane 0 RX analog override, calibration, VCO, DAC, AFE, scope, slicer, IQC, loopback, sample select, termination override, status, and `RX_ANA_CREG*` fields.
- `C20_PHY_CR1_LANE1_DIG_ASIC_LANE_*` and `C20_PHY_CR1_LANE1_DIG_ASIC_TX_*`: beginning of lane 1 ASIC lane and TX override/input/output fields.

These macros are consumed by AMD DCN 3.2 display and GPU code via inclusion of this header. Visible include users include `dmub_dcn32.c`, `gmc_v11_0.c`, DC GPIO, IRQ, resource, and clock-manager implementation files.

## Control Flow

There is no executable control flow in this chunk. Compile-time symbol lookup is the only behavior: downstream code combines register address definitions from related headers with these `__SHIFT` and `_MASK` constants to compose, extract, or update hardware bitfields.

The chunk's ordering follows hardware register layout rather than C control flow:

- It continues lane 0 TX analog status and control definitions.
- It moves through lane 0 RX ASIC override/input/output, power, calibration, CDR/DPLL, adaptation, statistic, IQC, and analog transfer definitions.
- It transitions into lane 1 ASIC lane/TX definitions near line 95394.

## State Model

The header itself holds no mutable state. The constants describe hardware state encoded in C20 PHY CR1 registers:

- Status fields such as `*_ACK`, `*_RESULT`, `*_DONE`, `*_STS`, `*_COUNT`, and `*_FINAL_CODE` represent values read from hardware.
- Control fields such as `*_EN`, `*_RESET`, `*_PSTATE`, `*_RATE`, `*_WIDTH`, `*_BYPASS`, and `*_OVRD_*` represent values written to hardware.
- Reserved masks are present for many registers and should generally be preserved/ignored by callers unless hardware documentation says otherwise.
- Multi-bit values use matching shift/mask pairs, for example cursor, DFE tap, VCO, calibration, power-state, DPLL, statistic, and adaptation fields.

## Dependencies

This chunk depends on the rest of `dcn_3_2_0_sh_mask.h` for:

- The include guard and license block.
- Adjacent register groups before and after this line range.
- Consistency with register address headers, especially the paired `dcn_3_2_0_offset.h` style headers used by AMD register access macros.

It also has a generated peer in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h` for at least some C20 PHY fields, indicating that these names may be shared or mirrored across DCN/DPCS register descriptions.

## Risks

- Any incorrect shift or mask value can silently corrupt hardware register programming because callers generally trust these generated constants.
- The chunk is highly repetitive and generated-style; manual edits risk desynchronizing shift/mask pairs or breaking naming conventions used by register access helpers.
- Several fields are active-low or override-enable style (`*_EN_N`, `*_OVRD_EN`, `*_BYPASS`, `*_DISABLE`), so semantic interpretation must come from hardware documentation or higher-level driver code, not from the macro names alone.
- Reserved fields are explicitly masked. Downstream writes must avoid clobbering reserved bits unless using full-register values from trusted initialization tables.
- This line range crosses from lane 0 to lane 1 definitions. Copy/paste or automated transformations must preserve lane numbers in symbol names.

## Unresolved Cross-Chunk References

- The chunk starts at line 93218 in the middle of `C20_PHY_CR1_LANE0_DIG_ANA_XF_TX_STAT_EQ_OUT_2`; the matching `__SHIFT` define for `TX_ANA_LEG_PULL_DIR_15_0` is on line 93217, outside this chunk.
- The chunk ends at line 95604 in the middle of `C20_PHY_CR1_LANE1_DIG_ASIC_TX_ASIC_OUT`; its `RESERVED_15_4__SHIFT` and all mask definitions begin at lines 95605-95609, outside this chunk.
- The next register group, `C20_PHY_CR1_LANE1_DIG_ASIC_TX_OVRD_MISC`, begins after this range and should be covered by the next chunk.
- Whole-file research needs adjacent chunks to determine whether every register group has complete shift/mask pairs and whether any generated naming anomalies exist outside this slice.
