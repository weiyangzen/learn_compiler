# Chunk Research: chunk_1ea716be1914_0002

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`  
Line range: 2435-4855

## Scope

This chunk is part of a generated AMD DPCS 3.1.4 ASIC register shift/mask header. It contains preprocessor constants only: 2,158 `#define` entries grouped by `//<register>` comment markers. There are no C functions, structs, enums, storage definitions, or executable statements in this range.

The visible register groups cover the tail of lane 1 RX power-control fields, the remainder of many lane 1 RX/digital/analog field definitions, the start of lane 2 digital ASIC and TX/RX field definitions, and the beginning of lane 2 RX statistic counters. The chunk has 263 visible register markers: 143 for `DPCSSYS_CR0_LANE1...` and 120 for `DPCSSYS_CR0_LANE2...`.

## APIs And Exports

The exported API is a set of C preprocessor names consumed by AMDGPU register access code and paired with register address constants from the matching offset header. Each field generally exposes two macros:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask, usually 16-bit wide with an `L` suffix.

The chunk starts with only mask definitions for the already-open `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` register. Its earlier shift definitions and first masks are outside this chunk. From line 2443 onward, most register groups include both shift and mask macros.

Major exported groups visible here include:

- Lane 1 RX power control: `RX_PSTATE_P0S`, `RX_PSTATE_P1`, `RX_PSTATE_P2`, and `RX_PWRUP_TIME_1` through `RX_PWRUP_TIME_3`.
- Lane 1 RX VCO calibration/status: `RX_VCO_CAL_CTRL_0` through `_2`, `RX_VCO_CAL_TIME_0` and `_1`, and `RX_VCO_STAT_0` through `_2`.
- Lane 1 RX CDR/DPLL/LBERT/alignment: `RX_ALIGN_XAUI_COMM_MASK`, `RX_LBERT_CTL`, `RX_LBERT_ERR`, `RX_CDR_CDR_CTL_0` through `_4`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and frequency-bound registers.
- Lane 1 RX adaptation/statistics: `RX_ADPTCTL_ADPT_CFG_0` through `_9`, reset/status controls, DFE/CTLE/VGA status, slicer controls, DAC selection, CR bank address/data, statistic match/control/counter fields, and statistic stop controls.
- Lane 1 MPHY and analog override/status groups: `DIG_MPHY_RX_*`, `DIG_ANA_TX_*`, `DIG_ANA_RX_*`, `DIG_ANA_STATUS_*`, signal detect, TX DCC DAC overrides, and direct `ANA_TX_*`/`ANA_RX_*` registers.
- Lane 2 digital ASIC interface groups: lane, TX, RX, RX EQ, RX CDR/VCO ASIC input/output and override fields, including request/acknowledge, power state, rate, width, low-power detect, termination, inversion, adaptation, DFE/VGA/CTLE, VCO load, and OCLA fields.
- Lane 2 TX power/control groups: `TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `_5`, DCC CR-bank/DAC fields, TX clock align, and TX LBERT.
- Lane 2 RX power/calibration/statistics groups: RX PSTATE, power-up timing, VCO calibration/status, CDR/DPLL/LBERT/alignment, adaptation status/configuration, and statistic controls through `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_4`.

## Control Flow

There is no runtime control flow in this chunk. The practical compile-time flow is naming and substitution:

1. Consumer code includes this header, usually alongside the corresponding DPCS 3.1.4 offset header.
2. Call sites combine a register address macro with these field shift/mask macros.
3. Register-helper macros or inline code use the mask and shift constants to compose writes or decode reads.

Within each register block, the generator orders all `__SHIFT` definitions first, followed by all `_MASK` definitions. Adjacent same-lane blocks form hardware-programming sequences conceptually, but this file does not enforce any order.

## State And Data Model

The "state" represented here is hardware register bit layout, not software memory state. Most masks are 16-bit fields, with common patterns such as:

- Single-bit enables or resets: `*_EN_MASK`, `*_RST_MASK`, `*_OVRD_EN_MASK`, `*_DONE_MASK`, `*_START_MASK`.
- Multi-bit values: `*_TIME_MASK`, `*_CNT_MASK`, `*_CODE_MASK`, `*_SEL_MASK`, `*_GAIN_MASK`, `*_FREQ_TUNE_MASK`, `*_LD_VAL_MASK`.
- Reserved regions: `RESERVED_*_MASK` and matching shifts. These should be preserved during read-modify-write sequences unless hardware documentation says otherwise.

Lane 1 and lane 2 definitions mirror many RX power, VCO, CDR, DPLL, adaptation, and statistic blocks. Lane 2 additionally begins with digital ASIC override/input/output groups and TX power-control groups before entering its RX groups. The repeated field layout implies shared hardware IP templates instantiated per lane.

## Dependencies

This chunk depends on surrounding generated header conventions:

- The matching offset definitions in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h` provide register addresses. This chunk only provides bit positions and masks.
- Consumer code must use AMDGPU register access helpers or equivalent bitfield helpers correctly; these macros do not type-check field values or enforce reserved-bit handling.
- The file-level include guard, license/header metadata, and earlier/later register groups are outside this chunk.
- Naming consistency with other ASIC versions and neighboring lane blocks is important because consumers often select register families by ASIC generation and lane.

## Risks

- The chunk begins mid-register at line 2435. A tool reading only this chunk would see masks for `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` but miss that register's shift macros and first masks from lines 2418-2434.
- The chunk ends on the marker for `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` without its definitions. A chunk-local parser may incorrectly treat the marker as an empty register unless it considers the next chunk.
- These macros are generated and very repetitive. Manual edits are high risk: a one-bit shift/mask mismatch can silently corrupt hardware programming.
- Reserved masks are explicitly exported. Misusing them in writes can alter unspecified hardware behavior if consumers do not preserve existing values.
- Similar lane 1 and lane 2 names differ only by lane number and by some surrounding block coverage. Search/replace edits can easily target the wrong lane.
- Mask constants use `L` suffixes and mostly 16-bit values. Consumers that assume narrower signed types or fail to cast appropriately could encounter promotion surprises in generic bit operations.

## Unresolved Cross-Chunk References

- `DPCSSYS_CR0_LANE1_DIG_RX_PWRCTL_RX_PSTATE_P0` starts before this chunk. Lines 2418-2434 contain its register marker, all shift definitions, and first masks; this chunk contains only the remaining masks.
- The lane 1 TX LBERT block immediately preceding the start line belongs to the previous chunk and helps explain the transition into lane 1 RX power-control definitions.
- `DPCSSYS_CR0_LANE2_DIG_RX_STAT_STAT_CNT_5` is only a marker at line 4855 here. Its shift/mask definitions, `STAT_CNT_6`, calibration comparator clock control, additional match controls, and later lane 2 RX/stat/analog blocks continue after this chunk.
- File-level context, including include guards and any generated-file metadata, is outside the requested range and should be resolved by the final per-file merge.
