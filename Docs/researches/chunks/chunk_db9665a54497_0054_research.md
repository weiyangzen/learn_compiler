# Chunk Research: chunk_db9665a54497_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`  
Line range: 129632-132020

## Scope

This chunk is a generated-style register field header slice for AMD DCN 3.2 C20 PHY CR2 lane registers. It contains preprocessor `#define` constants only: field shift positions and bit masks for 16-bit register fields. There are no functions, structs, branches, loops, storage definitions, or direct register accesses in this range.

The chunk covers 2,389 source lines with 2,173 `#define` lines: 1,087 `__SHIFT` constants and 1,086 `_MASK` constants. It begins mid-register in the lane1 TX analog CREG05 mask list, then covers the end of lane1 TX analog override definitions, the lane1 RX ASIC/power/calibration/adaptation/stat/analog field definitions, and the start of lane2 TX ASIC and TX power-control definitions. It ends mid-register in `C20_PHY_CR2_LANE2_DIG_TX_PWRCTL_TX_STATUS`.

## APIs And Macro Surface

The API exposed by this chunk is the register field naming convention used elsewhere by AMDGPU DCN register access helpers:

- `C20_PHY_CR2_LANE<n>_<block>_<register>__<field>__SHIFT` gives the low bit position for a field.
- `C20_PHY_CR2_LANE<n>_<block>_<register>__<field>_MASK` gives the raw bit mask for the same field.
- Register comment markers, such as `//C20_PHY_CR2_LANE1_DIG_ASIC_RX_OVRD_IN_0`, group the following field constants by register but do not emit symbols.

Major lane1 RX macro groups in this chunk:

- ASIC RX override and ASIC input/output registers: `DIG_ASIC_RX_OVRD_IN_0` through `OVRD_IN_4`, `OVRD_SIGDET_IN`, `OVRD_VCO_IN`, `OVRD_EQ_IN_0` through `OVRD_EQ_IN_11`, `ASIC_IN_0` through `ASIC_IN_3`, `CDR_VCO_ASIC_IN`, `EQ_ASIC_IN_*`, `ASIC_OUT_0`, and `OVRD_MISC`.
- RX power-control registers: `DIG_RX_PWRCTL_RX_PSTATE_P0`, `P0S`, `P1`, `P2`, `RX_PWRUP_TIME_0`, `RX_PWRUP_TIME_1`, `RX_CTL`, and `RX_STATUS`.
- RX VCO calibration and CDR/DPLL registers: `RX_VCO_CAL_CTRL_0` through `CTRL_2`, `RX_VCO_CAL_TIME_*`, `RX_VCO_STAT_*`, `RX_CDR_CDR_CTL_*`, `RX_CDR_STAT`, `RX_DPLL_FREQ`, and frequency bounds.
- RX adaptation and status registers: `RX_ADPTCTL_ADPT_CFG_*`, reset and status fields for attenuation/VGA/CTLE/DFE taps, DCC offsets, fast flags, SSM settings, final codes, `RX_STAT_*` match/stat/sample/count controls, and IQC controls.
- RX analog transfer/register fields: `DIG_ANA_XF_RX_*`, including control/power override outputs, signal detect calibration, VCO override outputs, calibration, VDAC/DAC controls, AFE override inputs, scope/slicer/IQ/IQC controls, loopback/update/sample selectors, termination code outputs, status in/out, and RX analog CREG00 through CREG11 plus CREG override registers.

Lane2 coverage starts at `C20_PHY_CR2_LANE2_DIG_ASIC_LANE_OVRD_IN`, then covers lane2 TX ASIC override/input/output/misc fields and TX power-control fields through most of `DIG_TX_PWRCTL_TX_CTL`. It also includes the opening `__SHIFT` and first masks for `DIG_TX_PWRCTL_TX_STATUS` immediately after the requested range boundary.

## Control Flow

There is no runtime control flow in this chunk. The effective control relationship is compile-time substitution: call sites include this header and pass these constants into register read/modify/write helpers or generated register field macros.

Operationally, each register block follows a deterministic layout:

1. A `//<register>` comment identifies the register.
2. All field `__SHIFT` constants are listed in increasing bit order.
3. Matching `_MASK` constants follow, usually in the same field order.

Consumers are expected to combine a field value with its `__SHIFT` and `_MASK`, or use common AMDGPU macros that do this internally. Incorrect pairing across lanes, registers, or fields would silently produce the wrong bit encoding because these are plain preprocessor constants.

## State And Data Semantics

This chunk defines no C objects and has no mutable state. The state represented by the macros is hardware state in C20 PHY CR2 lane registers.

Visible state domains include:

- Lane1 RX reset, invert, data enable, request, low-power detect, power state, rate/width, CDR tracking, SSC, disable, VCO configuration, DCC, signal detection, equalizer and DFE tap controls.
- Lane1 RX power state recipes for P0, P0S, P1, and P2, including analog bias/reference/reset/data/DFE/termination/PI/DFE power controls and fast-start gating.
- Lane1 RX calibration and status fields for VCO calibration, CDR lock/frequency status, DPLL frequency bounds, adaptation control/status, statistical match/count machinery, and IQ correction.
- Lane1 RX analog front-end state: AFE, slicer, VDAC, DAC, DCC, signal-detect calibration, loopback, IQ/IQC, termination code, and analog CREG bitfields.
- Lane2 TX state: lane override values, TX reset/invert/data/request/LPD/PSTATE/rate/width/PCS invert/VBOOST-related overrides, TX ASIC input/output fields, TX power state recipes, TX power-up timing, TX control bits, and the beginning of TX status.

Many fields are paired with `_OVRD_EN` bits. These indicate a common override pattern: one field carries the override value and a neighboring enable bit selects whether hardware should honor the override. The header does not define when these overrides should be set; sequencing belongs to the driver code using the macros.

Reserved fields are explicitly represented, often covering unused high bits such as `RESERVED_15_13_MASK` or whole registers such as `RESERVED_15_0_MASK`. These should generally be preserved or left at documented reset values by consumers unless a hardware programming guide says otherwise.

## Dependencies

Direct dependencies are only the C preprocessor and any translation unit that includes this generated header. The constants are meaningful only when paired with the corresponding register address definitions from neighboring AMD DCN 3.2 ASIC register headers, likely the same `asic_reg/dcn` family.

Expected downstream users include AMDGPU DCN link/PHY code that programs DisplayPort/PHY registers through register access helpers. This chunk does not include those helpers or address definitions, so the mapping from symbolic field masks to actual MMIO addresses is outside this range.

The lane and block naming is a dependency contract: call sites must use the same lane number and register block in both address and mask/shift macros. For example, a `LANE1` mask applied to a `LANE2` register may have the same bit layout in duplicated blocks, but that is not guaranteed by this chunk.

## Risks

- The requested range starts at line 129632 in the mask portion of `C20_PHY_CR2_LANE1_DIG_ANA_XF_TX_ANA_CREG05`; the matching register comment and earlier shift fields are outside this chunk. A merged report must reconcile this boundary with the previous chunk.
- The requested range ends at line 132020 inside `C20_PHY_CR2_LANE2_DIG_TX_PWRCTL_TX_STATUS`; remaining masks for `TX_PWRSM_STATE` and reserved status bits continue after this chunk.
- Because all definitions are raw preprocessor constants, duplicate names, stale generated values, or mask/shift mismatches would not be caught by type checking. Validation depends on generator correctness, compiler duplicate-definition diagnostics, and hardware tests.
- Reserved field masks appear throughout the chunk. Writing reserved bits can be risky on hardware, particularly in analog PHY and power-control registers.
- Override enable/value pairs are easy to misuse: setting a value field without its `_OVRD_EN` bit may have no effect, while enabling an override at the wrong time may bypass hardware-controlled PHY sequencing.
- Power-state and power-up timing fields affect analog bring-up and link stability. Mistakes in P0/P0S/P1/P2 or timing constants can cause intermittent training, signal-detect, CDR, DFE, or low-power transition failures.

## Unresolved Cross-Chunk References

- Previous chunk: the full definition of `C20_PHY_CR2_LANE1_DIG_ANA_XF_TX_ANA_CREG05` begins before line 129632. This chunk contains only its trailing mask constants.
- Next chunk: `C20_PHY_CR2_LANE2_DIG_TX_PWRCTL_TX_STATUS` starts near the end of this chunk and continues after line 132020.
- Address definitions for all registers are outside this header slice, so this chunk alone cannot identify MMIO offsets or register indexing.
- Runtime users of these masks and shifts are outside this chunk. Any behavioral interpretation of sequencing, reset defaults, lock polling, or calibration ordering must be resolved from driver code and hardware documentation in other chunks/files.
