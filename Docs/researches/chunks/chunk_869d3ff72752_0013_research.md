# Chunk Research: chunk_869d3ff72752_0013

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_sh_mask.h`
Line range: 29279-31731

## Scope

This chunk is a middle slice of the generated DPCS 3.1.4 shift/mask header. It contains C preprocessor constants for DPCSSYS CR1 bitfields, not executable logic. The visible lines define `__SHIFT` and `_MASK` macros for 16-bit-looking PHY/register fields in RAWAON lane, supervisor, and LANEX blocks.

The range contains 2,136 `#define` directives and 317 register-comment anchors. Major visible groups are:

- The tail of `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`.
- Full `DPCSSYS_CR1_RAWAONLANE3_DIG_*` field definitions for lane 3 RX adaptation, DFE, signal detect, DCC, firmware config, override/status, and lane mode registers.
- A parallel `DPCSSYS_CR1_RAWAONLANEX_DIG_*` group with the same generic lane-X RAWAON field pattern.
- `DPCSSYS_CR1_SUPX_DIG_*` and `DPCSSYS_CR1_SUPX_ANA_*` supervisor/PLL fields for reference clocks, MPLLA/MPLLB overrides, SSC values, charge pump controls, ASIC input/status views, bandgap, prescaler, RTUNE, MPLL power control, timers, calibration, analog override outputs, and PMIX outputs.
- `DPCSSYS_CR1_LANEX_DIG_*` ASIC override/input/output fields for lane, TX, RX, RX EQ, RX CDR/VCO, OCLA, and TX power-state/power-up timing registers.

The chunk begins inside an existing register definition and ends after only the first field of `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3`, so both boundaries require neighboring chunks for complete register coverage.

## APIs And Data Defined

The public API surface is macro data. Each field uses the generated naming form:

- `DPCSSYS_CR1_<REGISTER>__<FIELD>__SHIFT` for the bit position.
- `DPCSSYS_CR1_<REGISTER>__<FIELD>_MASK` for the field mask.

These macros are consumed together with `dpcs_3_1_4_offset.h`, whose `ixDPCSSYS_CR1_*` constants name the corresponding indirect DPCS registers. This chunk does not define register offsets, base indices, structs, enums, functions, or inline helpers.

Important field families visible in the chunk include:

- RX adaptation/readback values: `IQ_ADPT_VAL`, `ATT_ADPT_VAL`, `VGA_ADPT_VAL`, `CTLE_BOOST_ADPT_VAL`, `CTLE_POLE_ADPT_VAL`, `DFE_TAP*_ADPT_VAL`, adaptation done/status, slicer controls, phase adjust, and FOM-related fields.
- Fast/calibration controls: `FAST_RX_*`, `FAST_TX_*`, `FAST_SUP`, `FAST_FLAGS_2`, lane common calibration for MPLL/RCAL, RX signal detect calibration/filter/codes, VREFGEN and DCC calibration code fields.
- Override and ASIC interface fields: `*_OVRD_IN`, `*_OVRD_OUT`, `*_ASIC_IN`, and `*_ASIC_OUT` macros for TX/RX power, reset, clock, data, lane master, repeater, shift/ack, equalizer, detect, termination, PWM, and CDR/VCO controls.
- Supervisor PLL and clock controls: reference clock overrides, MPLLA/MPLLB divided and HDMI clocks, MPLLA/MPLLB analog override inputs, SSC peak/stepsize, CP/CP_GS, supervisor override outputs, level controls, bandgap, RTUNE, MPLL power control status/timers/calibration, and analog DAC/status outputs.
- LANEX TX power sequencing: P0, P0S, P1, P2 state bitfields and early TX power-up timers.

Many registers expose paired value and override-enable fields. For example, supervisor and LANEX override registers repeatedly define a hardware value bitfield followed by an `*_OVRD_EN` or similar enable mask that controls whether the override is active.

## Control Flow

There is no runtime control flow in this chunk. It is a generated macro table used by later C macro expansion.

The typical consuming flow is:

1. DCN 3.1.4 resource code includes `dpcs_3_1_4_offset.h` and this `dpcs_3_1_4_sh_mask.h`.
2. Register helper macros select an indirect DPCS register address from the offset header.
3. Field helper macros use this header's `__SHIFT` and `_MASK` constants to compose, extract, or update individual bitfields.
4. The resulting values are passed to MMIO or indirect DPCS access helpers in display initialization, link/PHY setup, clock/PLL configuration, or diagnostics.

Incorrect shift/mask data affects control flow indirectly: callers may still compile and execute, but branch conditions based on status fields or writes to enable/override fields can target the wrong bit.

## State And Data Effects

The chunk has no mutable program state and performs no reads or writes by itself. Its constants describe hardware register layout for DPCS CR1 state.

Hardware state represented by these fields includes RAWAON lane 3 and lane-X RX adaptation state, DFE/CTLE/VGA/IQ calibration values, RX signal-detect filtering and calibration, TX DCC controls, firmware configuration bits, lane transceiver mode, supervisor reference clock and PLL controls, MPLL lock/calibration/timer state, analog bandgap and RTUNE controls, LANEX TX/RX override paths, and TX power-state/power-up sequencing.

Reserved-field macros are common. They are part of the generated register contract and are useful for full-register masks, validation, and documentation, but consumers should not treat them as stable programmable features.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn314/dcn314_resource.c` includes this file together with `dpcs_3_1_4_offset.h`, `dcn_3_1_4_offset.h`, and `dcn_3_1_4_sh_mask.h`.
- The matching offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_3_1_4_offset.h`; it supplies the `ixDPCSSYS_CR1_*` register identifiers that correspond to the shift/mask macros in this chunk.
- Field update/extraction depends on AMD display register helper macros from `reg_helper.h` and local DCN 3.1.4 resource initialization patterns.
- Hardware meaning depends on the generated DPCS register database. This header gives bit positions and masks but not higher-level sequencing rules.
- Neighboring DPCS revision headers are comparison references only; this file is the DPCS 3.1.4 field-layout contract used by the visible DCN 3.1.4 include path.

## Risks And Invariants

- Numeric fidelity is the key invariant. A changed `__SHIFT` or `_MASK` can silently corrupt bitfield writes or status reads while preserving compilation.
- Shift and mask macros for a field must agree. For example, a field shifted by `0xa` should have a mask covering the expected bits at that position.
- Instance prefixes encode hardware topology. `RAWAONLANE3` names a concrete lane, while `RAWAONLANEX`/`LANEX` names generic lane-X register patterns; mixing them can target the wrong indirect address or field set.
- Many fields are single-bit enable/override controls adjacent to value fields. Accidentally using an enable mask as a value mask, or vice versa, can force hardware override behavior rather than merely setting a value.
- Full-width `VAL_MASK` definitions such as `0xFFFFL` are intentional for raw adaptation-control words and should not be reduced just because other fields are narrower.
- `RESERVED_*` masks should normally be preserved or avoided according to existing helper conventions. Treating reserved bits as feature bits is a hardware-compatibility risk.
- The file is generated. Manual edits are high risk unless they are backed by the authoritative register source or a documented hardware correction.

## Unresolved Cross-Chunk References

- Lines before 29279 contain the start of `DPCSSYS_CR1_RAWAONLANE2_DIG_RX_SIGDET_CONFIG`, including the comment anchor and the shift macros for `RX_SIGDET_HF_FILTER_COUNTER`, `RX_SIGDET_LF_FILTER_COUNTER`, and `RX_SIGDET_LF_HOLD`.
- `DPCSSYS_CR1_RAWAONLANE2_DIG_TX_DCC_CONFIG` appears as a comment-only anchor at line 29284 in this chunk; any actual field definitions, if present in the generated source, must be resolved from adjacent chunks.
- Lines after 31731 contain the rest of `DPCSSYS_CR1_LANEX_DIG_TX_PWRCTL_TX_PWRUP_TIME_3`, including `TX_VBOOST_DIS_TIME_13`, reserved field definitions, and the masks for the fields whose register starts here.
- Later LANEX TX power-up/down timing registers and any file-level footer/closing include guard are outside this range.
- Runtime users that exercise these fields are outside this header; this chunk only supplies compile-time field layout to those code paths.
