# Chunk Research: chunk_f881cb26189c_0027

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_2_0_sh_mask.h`
Line range: 63959-66349

## Scope

This chunk is a slice of a generated AMD DCN 3.2 register shift/mask header. It contains preprocessor constants only: register-name comments followed by `#define` symbols for bitfield shifts and pre-shifted masks. There are no C functions, structs, enums, storage definitions, branches, loops, or runtime side effects.

The range starts at the tail of `C20_PHY_CR0_LANE1_DIG_RX_ADPTCTL_RST_ADPT_CFG`, then covers the rest of a large lane-1 RX area: adaptation status/configuration, RX statistics, IQ correction, analog transfer RX override/status/control fields, and analog RX CREG fields. It then transitions to lane-2 definitions and covers lane override, TX ASIC override/input/output fields, TX power control, TX DCC/stat/clock-align/LBERT/FIFO fields, analog transfer TX fields, and the beginning of lane-2 RX ASIC override/input/EQ fields. The chunk ends inside `C20_PHY_CR0_LANE2_DIG_ASIC_RX_EQ_ASIC_IN_1`, after its shift macros but before its masks.

## APIs And Exported Surface

The exported API is the macro namespace consumed by AMD GPU/DCN code that builds, updates, or decodes hardware register values. The local naming contract is:

- `<REGISTER>__<FIELD>__SHIFT` gives the field's bit position.
- `<REGISTER>__<FIELD>_MASK` gives the field's already-positioned bit mask.
- Comments such as `//C20_PHY_CR0_LANE2_DIG_ASIC_TX_OVRD_IN_0` identify the register-like group that the following shift/mask macros describe.

There are about 2,170 `#define` entries under 221 visible register comment blocks in this line window. Most groups are 16-bit hardware register layouts with single-bit flags, small enumerated control fields, byte-sized calibration/status fields, and `RESERVED_*` masks that preserve undocumented bits.

Major exported register groups in this chunk include:

- Lane-1 RX adaptation controls/status: ATT/VGA/CTLE/DFE tap status, VDAC offsets, slicer controls, adaptation reset/config fields, RX DCC offset override fields, fast flags, SSM configuration/final code fields.
- Lane-1 RX statistic and IQ correction groups: load/data/match/stat controls, sample counters, statistic counters, stop/status shadow fields, IQC reset/config/status fields.
- Lane-1 analog transfer RX groups: RX control/power/VCO/CAL/DAC/DCC/AFE override fields, scope and slicer controls, IQ/IQC bypass/data controls, loopback/update/sample selects, termination override fields, status in/out fields, and `ANA_CREG00` through `ANA_CREG11` plus CREG override selectors.
- Lane-2 ASIC/TX groups: lane override/input, TX override inputs 0-5, TX override output, TX ASIC input/output, miscellaneous override, TX pstate P0/P0S/P1/P2, power-up timing, TX control/status, TX DCC offsets/status, TX statistics, TX clock alignment, LBERT pattern/control, level calculation, and FIFO control.
- Lane-2 analog transfer TX groups: TX override outputs, termination and clock override outputs, DCC enable/config/calibration controls, statistic override/output/input fields, and `ANA_CREG00` through `ANA_CREG05` plus CREG override selectors.
- Lane-2 RX ASIC groups: RX override inputs 0-4, signal detect and VCO override inputs, RX EQ override inputs 0-4, override output, ASIC RX inputs 0-3, CDR VCO ASIC input, and the start of RX EQ ASIC input fields.

## Control Flow

There is no runtime control flow in this chunk. The only flow is compile-time inclusion by other C translation units. Once included, callers can use these constants in register helper macros or direct bit operations.

The generated ordering is regular: a register comment precedes field `__SHIFT` macros and then corresponding `_MASK` macros. Some groups are boundary-incomplete because the requested range begins and ends in the middle of generated register sections; this does not affect C preprocessing when the full header is included, but it matters for chunk-level research and merge validation.

## State And Data Model

This header chunk does not allocate or mutate software state. It encodes hardware state layout as constants for C20 PHY CR0 lane-1 and lane-2 digital/analog fields.

The visible hardware state model is lane-scoped:

- Lane-1 coverage is RX-oriented, especially adaptive equalization, DFE/CTLE/VGA/ATT state, slicer and VDAC offsets, DCC calibration, statistics collection, IQ correction, and analog RX calibration/override/status registers.
- Lane-2 coverage starts a new per-lane namespace and includes TX control/state first, then analog TX calibration/status, then RX ASIC override/input/EQ state. The lane-2 fields mirror the same hardware themes as lane 1 but are in a different lane instance and partially different TX/RX register group.
- Override fields usually pair a value field with an `*_OVRD_EN`, `*_OVRD_VAL`, or similarly named enable bit, implying downstream code must explicitly enable manual control before a value field affects hardware.
- Status fields expose adaptation completion, ACK/VALID, power state, calibration done, statistic counters, DCC values, EQ settings, and signal detect/calibration state.

Most masks are 16-bit, using `0x....L` constants. The `RESERVED_*` fields document unused bit ranges that callers should avoid modifying except through read-modify-write helpers that preserve them.

## Dependencies And Integration

This chunk depends on the rest of `dcn_3_2_0_sh_mask.h` for complete macro groups and on companion generated register/address headers for actual register offsets. By itself it supplies only bit positions and masks; it does not identify MMIO addresses or implement accessors.

Likely consumers are AMD DRM DCN PHY/link code that programs C20 PHY CR0 lane registers during link training, display link enable/disable, TX power-state transitions, RX adaptation, DCC/IQ calibration, loopback/test modes, and diagnostic statistic collection. Integration depends on kernel register helper conventions that combine a value, its `__SHIFT`, and `_MASK` when writing fields or extracting fields from register reads.

The register names expose dependencies on several hardware subblocks:

- RX adaptation and signal quality blocks: ATT, VGA, CTLE, DFE taps, slicers, DCC, IQC, and SSM.
- Statistic collection blocks: match controls, sample counters, statistic counters, shadow counters, stop controls, and calibration comparator clock controls.
- Analog transfer blocks: AFE, VCO, DAC/DCC calibration, termination code, loopback, sample selection, and CREG tuning registers.
- ASIC boundary blocks: override inputs/outputs and ASIC input/output status fields that bridge firmware/driver control and internal PHY signals.
- TX support blocks: pstate programming, power-up timers, DCC, clock alignment, LBERT test pattern generation, FIFO, and level calculation.

## Risks

The main risk is generated-data correctness. An incorrect shift or mask will compile cleanly but can make downstream code write the wrong bits in PHY registers, causing link training, calibration, power sequencing, or diagnostics to fail in hardware-specific ways.

The repeated lane and subblock patterns create copy/generation risk. Lane-2 TX/RX macros are very similar to other lane instances, so a wrong prefix, field width, or reserved range may be hard to detect in review without comparing against adjacent generated lanes or authoritative hardware specs.

Boundary incompleteness is relevant for chunk merging. The first two lines are only the final masks for `LANE1_DIG_RX_ADPTCTL_RST_ADPT_CFG`; the corresponding comment and shift macros are before this chunk. The final register group, `LANE2_DIG_ASIC_RX_EQ_ASIC_IN_1`, has its shift macros in this chunk and its mask macros immediately after the range.

The macros use `L`-suffixed integer constants. These values are generally 16-bit in this chunk, but downstream code should still avoid signed intermediate assumptions and rely on established kernel register-field helper patterns.

There is no type safety tying a shift to its matching mask or register prefix. Mixed lane prefixes, TX/RX groups, or unrelated fields can be combined accidentally and still compile.

## Unresolved Cross-Chunk References

- Previous chunk is needed to complete `C20_PHY_CR0_LANE1_DIG_RX_ADPTCTL_RST_ADPT_CFG`, including its register comment and most shift/mask entries before line 63959.
- Previous chunks are also needed for earlier lane-1 RX ADPTCTL groups that establish the full generated order before the visible `ATT_STATUS` continuation.
- Next chunk is needed to complete `C20_PHY_CR0_LANE2_DIG_ASIC_RX_EQ_ASIC_IN_1`, specifically its `EQ_DFE_TAP1`, `EQ_AFE_RATE`, `EQ_AFE_BIAS`, and `EQ_AFE_VCM_ADJ` mask macros after line 66349.
- Next chunk is needed for subsequent lane-2 RX ASIC output/misc and any remaining lane-2 RX generated groups.
- Whole-file merge should compare lane-1 and lane-2 repeated PHY register layouts against adjacent chunks to verify that boundary splits did not hide missing or inconsistent generated fields.
