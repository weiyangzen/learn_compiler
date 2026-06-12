# Chunk Research: chunk_36f85ec5fff9_0054

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 129787-132176

## Scope

This chunk is a generated-style AMD DCN 4.1.0 register field mask header slice. It contains only C preprocessor constants for DPCSSYS CR3 lane PHY/register fields: each hardware field is represented by a `__SHIFT` value and a `_MASK` value. There are no functions, structs, enums, variables, branches, loops, or direct MMIO operations in this range.

The slice spans 2,390 source lines and contains 2,182 `#define` lines: 1,091 `__SHIFT` definitions and 1,091 `_MASK` definitions across 209 visible register blocks. It starts inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1` and then covers the rest of lane1 analog TX/RX field definitions, most of lane2 digital ASIC/TX/RX power, calibration, adaptation, statistics, and analog override/status field definitions. It ends inside `DPCSSYS_CR3_LANE2_ANA_TX_ATB1`.

## APIs And Macro Surface

The exported API surface is a flat macro namespace consumed by AMDGPU DCN code and generated register helpers:

- `DPCSSYS_CR3_LANE<n>_<block>_<register>__<field>__SHIFT` gives the low bit position of a field.
- `DPCSSYS_CR3_LANE<n>_<block>_<register>__<field>_MASK` gives the raw bit mask for that field.
- `//DPCSSYS_CR3_...` comments group the following field constants by register, but do not emit symbols.

Visible lane1 register groups include:

- The tail of signal-detect override output `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`, plus `SIGDET_OVRD_OUT_2`.
- Lane1 digital-to-analog TX override outputs for DCC DAC and TX miscellaneous override control: `DIG_ANA_TX_DCC_DAC_OVRD_OUT`, `DIG_ANA_TX_DCC_DAC_OVRD_OUT_2`, and `DIG_ANA_TX_OVRD_OUT_2`.
- Lane1 analog TX blocks for measurement override, power override, alternate bus, ATB selection, DCC DAC/control, termination code/control, override clock, miscellaneous TX controls, mux selection, voltage regulation, and reserved registers.
- Lane1 analog RX blocks for clocking, CDR/deserializer, SLC, power control, signal detect/squelch, calibration, ATB/regref measurement, VDAC range, CDR voltage regulation, and RX voltage regulation.

Visible lane2 register groups include:

- Digital ASIC lane override/input/output blocks: `DIG_ASIC_LANE_OVRD_IN`, `DIG_ASIC_TX_OVRD_IN_0` through `_5`, `DIG_ASIC_TX_OVRD_OUT` and `_OUT_1`, `DIG_ASIC_RX_OVRD_IN_0` through `_6`, RX EQ override inputs, lane ASIC inputs, TX/RX ASIC inputs/outputs, RX CDR VCO ASIC inputs, and OCLA.
- TX power and timing blocks: `DIG_TX_PWRCTL_TX_PSTATE_P0`, `P0S`, `P1`, `P2`, `TX_PWRUP_TIME_0` through `_5`, DCC CR bank address/data, DCC DAC control/range/select/ack/address, TX clock alignment, and TX LBERT control.
- RX power, VCO calibration, CDR/DPLL, adaptation, and status blocks: `DIG_RX_PWRCTL_RX_PSTATE_*`, RX power-up timings, `DIG_RX_VCOCAL_RX_VCO_CAL_CTRL_*`, VCO calibration timing/status registers, RX alignment mask, RX LBERT control/error, `DIG_RX_CDR_CDR_CTL_*`, `DIG_RX_CDR_STAT`, DPLL frequency/bounds, `DIG_RX_ADPTCTL_ADPT_CFG_*`, adaptation reset/status/DAC select registers, and `DIG_RX_STAT_*` match/stat/sample/count controls.
- MPHY and analog bridge blocks: MPHY RX PWM/termination/stable-count controls, `DIG_ANA_TX_*` override/equalization/termination outputs, `DIG_ANA_RX_*` control/power/VCO/calibration/DAC/AFE/scope/slicer/IQ/signal-change/phase-adjust outputs, `DIG_ANA_STATUS_*`, RX termination/signal-detect/MPHY override outputs, and the beginning of lane2 analog TX ATB definitions.

The macros are plain C preprocessor definitions with no type safety. Their correctness depends on consumers using a matching lane, register address, field mask, and field shift.

## Control Flow

There is no runtime control flow in this chunk. The only operational pattern is compile-time substitution when a translation unit includes this header and passes these constants to register access helpers.

The repeated generated layout is:

1. A register comment marker names the hardware register.
2. Field `__SHIFT` constants appear in bit-position order.
3. Corresponding `_MASK` constants appear in the same field order.

Driver-side control flow is outside this chunk. In practice, downstream code will use these constants in read/modify/write sequences, polling loops, link-training procedures, calibration setup, or debug paths. This header does not define those sequences; it only provides the field encodings they rely on.

## State And Data Semantics

This chunk defines no in-memory state. The represented state is hardware state in DPCSSYS CR3 lane 1 and lane 2 PHY registers.

Important state domains visible in the field names include:

- TX analog control: DCC calibration ranges and controls, termination code programming, TX power override, loopback, reference generator and clock/data enable bits, fast-start, clock loopback, ACJTAG, alternate bus routing, ATB measurement muxes, voltage regulation, and reserved analog fields.
- RX analog control: RX clock selection/delay, CDR/deserializer parameters, squelch/signal-detect thresholds, RX power/control bits, calibration codes, ATB measurement points, VDAC ranges, CDR VREG, and RX VREG control.
- Lane2 ASIC override and observation state: TX/RX reset, data enable, request, rate/width, low-power detect, electrical/PCS control, equalization/DFE-related fields, VCO controls, status outputs, and OCLA/debug selection.
- Lane2 power state recipes: P0, P0S, P1, and P2 register fields for TX/RX analog enable/reset/standby/termination/DFE-related behavior, plus power-up timing registers that represent hardware sequencing delays.
- Lane2 calibration and recovery state: VCO calibration control/time/status, CDR control/status, DPLL frequency and frequency bounds, RX adaptation configuration, attenuation/VGA/CTLE/DFE status, DAC selections, slicer levels, and statistical counters/match controls.
- MPHY and analog bridge state: PWM control, RX termination low-speed control, analog TX/RX override outputs, AFE/CTLE/scope/slicer controls, IQ phase/sense controls, analog signal-change enable bits, termination code override outputs, and status reporting.

Many fields follow an override/value convention. For example, a value field is paired with an `_OVRD_EN`, `OVRD_`, or similarly named enable bit that controls whether hardware uses the software-provided value. This chunk does not document reset defaults or legal sequencing for those override enables.

Reserved fields are explicitly defined as masks and shifts, often covering high bits such as `RESERVED_15_8`, `RESERVED_15_13`, or similar ranges. Consumers should generally preserve reserved bits unless hardware documentation or generated register programming rules say otherwise.

## Dependencies

The only direct language dependency is the C preprocessor. The constants become meaningful when combined with:

- Matching DPCSSYS CR3 register address definitions from neighboring generated AMD DCN 4.1.0 ASIC register headers.
- AMDGPU register access helpers that combine field values, masks, and shifts for MMIO read/modify/write operations.
- DCN link/PHY, DisplayPort, power-management, calibration, debug, or bring-up code that knows when these fields should be programmed.

The chunk depends on strict naming consistency. A caller must pair `DPCSSYS_CR3_LANE2_*` masks with lane2 register addresses, and `LANE1` masks with lane1 register addresses. Some duplicated lane fields may have identical bit layouts, but this file does not guarantee that all duplicated blocks are interchangeable.

## Risks

- The range starts at line 129787 inside `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1`; the register comment and earlier fields for `RX_ANA_SIGDET_HF_THRESH`, `RX_ANA_SIGDET_HF_THRESH_OVRD_EN`, `RX_ANA_SIGDET_HF_CAL_TUNE`, and `RX_ANA_SIGDET_CAL_TUNE_OVRD_EN` are outside this chunk.
- The range ends at line 132176 inside `DPCSSYS_CR3_LANE2_ANA_TX_ATB1`; remaining masks for `MEAS_ATB_CAL_IREF`, `MEAS_ATB_VREG`, `MEAS_ATB_VPH_HALF`, and `RESERVED_15_8`, plus the next `ANA_TX_ATB2` register, continue after this chunk.
- Mask/shift definitions are untyped macros. A wrong lane, wrong register, or wrong field pairing can compile cleanly while programming the wrong hardware bits.
- Reserved fields are exposed as named masks. Accidentally writing them may affect undocumented analog PHY behavior.
- Override-enable fields are high risk because value and enable bits must be coordinated. Setting a value without enabling the override may do nothing; enabling an override with a stale value may disrupt hardware-managed link, calibration, or power sequencing.
- TX/RX power-state and power-up timing macros are particularly sensitive. Incorrect use can cause link training failures, CDR instability, signal-detect errors, calibration failures, or bad low-power state transitions.
- Status and counter fields are adjacent to control fields in the macro namespace. Callers need to know from the address/register definitions and hardware guide whether a field is read-only, write-one-to-clear, self-clearing, or writable control.

## Unresolved Cross-Chunk References

- Previous chunk: full context for `DPCSSYS_CR3_LANE1_DIG_ANA_SIGDET_OVRD_OUT_1` starts before line 129787.
- Next chunk: `DPCSSYS_CR3_LANE2_ANA_TX_ATB1` continues after line 132176, followed by `DPCSSYS_CR3_LANE2_ANA_TX_ATB2` and later lane2 analog TX/RX definitions.
- Register address macros are outside this slice, so this report cannot map these masks/shifts to MMIO offsets.
- Runtime users are outside this chunk. Sequencing for power states, calibration, adaptation, signal detect, DCC, CDR/DPLL, and override programming must be resolved in driver code and hardware documentation.
- Reset values, access modes, and side effects are not represented in this header slice. They must be inferred from generated register metadata, other headers, or hardware programming guides.
