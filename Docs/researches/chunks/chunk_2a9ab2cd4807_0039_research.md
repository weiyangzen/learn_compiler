# Chunk Research: chunk_2a9ab2cd4807_0039

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dpcs/dpcs_4_2_3_sh_mask.h`
Line range: 92426-94917

## Scope

This chunk is part of a generated AMD DPCS 4.2.3 register shift/mask header. It contains preprocessor-only bitfield definitions: 1,166 `__SHIFT` macros and 954 `_MASK` macros across 2,492 lines. There are no functions, structs, inline helpers, or runtime statements in this range.

The chunk starts in the middle of `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2` and continues through lane-local RAWAON digital field groups for lane 1 tail, full lane 2, full lane 3, and generic lane X. It then enters shared `DPCSSYS_CR4_SUPX_DIG_*` and `DPCSSYS_CR4_SUPX_ANA_*` support/PLL fields and ends inside `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4`.

## API Surface

The exposed API is the macro naming convention consumed by AMD display/DPCS register access code:

- Register-field shifts use `REGISTER__FIELD__SHIFT`.
- Register-field masks use `REGISTER__FIELD_MASK`.
- Masks are mostly 16-bit literals with `L` suffix, commonly `0xFFFFL`, reserved upper-byte masks such as `0xFF00L`, or narrow field masks such as `0x007FL`.
- The macros do not include register addresses; those are expected from companion address headers or generated register tables.

Major macro families in this chunk:

- `DPCSSYS_CR4_RAWAONLANE1_DIG_*`: tail of lane 1 fields, including fast flags, RCAL status, TX/RX overrides, RX LOS/sigdet controls, RX DCC calibration codes, TX DCC bank access, firmware config, and lane transceiver mode fields.
- `DPCSSYS_CR4_RAWAONLANE2_DIG_*`, `DPCSSYS_CR4_RAWAONLANE3_DIG_*`, and `DPCSSYS_CR4_RAWAONLANEX_DIG_*`: repeated lane-local definitions for adaptation, DFE/AFE offsets, phase adjustment, MPLL coarse tune, power-up status, fast calibration flags, MPLL disable, sigdet, DCC calibration, firmware config, and lane mode.
- `DPCSSYS_CR4_SUPX_DIG_*`: shared support digital fields for IDCODE, refclk overrides, MPLLA/MPLLB div and HDMI clock overrides, MPLL override input registers, SSC peak/stepsize fields, fractional-N fields, charge-pump override fields, support-level overrides, prescaler overrides, debug, ASIC input mirrors, reset/refclk/rtune handshakes, bandgap, and CP ASIC inputs.
- `DPCSSYS_CR4_SUPX_ANA_*`: shared support analog fields for prescaler, rtune, bandgap/reference selection, analog test bus measurement, MPLLA analog misc/override/ATB/control/reserved fields, and the beginning of matching MPLLB analog fields.

## Control Flow

There is no executable control flow in this chunk. Control semantics are implicit in how downstream code composes register values:

- `*_OVRD_EN`, `*_OVR_EN`, `OVRD_*`, and `*_OVRD` fields gate whether software override values are honored by hardware.
- `*_INIT`, `*_DONE`, `*_PWRUP_DONE`, `RTUNE_REQ`, and `RTUNE_ACK` fields represent hardware sequencing or status handshakes that driver code may poll or assert elsewhere.
- Paired value/enable fields appear repeatedly, for example TX/RX disable overrides, sigdet output overrides, PLL clock/divider overrides, and MPLL analog reset/calibration overrides.
- Split multi-register values such as SSC peak/stepsize and fractional-N quotient/remainder/denominator require ordered writes by consumers outside this header.

## State Modeled

The lane-local state covers receiver adaptation and calibration:

- AFE/DFE offsets, reference levels, phase adjust, IQ adjust, ATT/VGA/CTLE/DFE tap adaptation, adaptation-done status, and FOM readings.
- Fast calibration flags for RX/TX DCC, VPHUD, VREF, sigdet, continuous calibration/adaptation, and TX rtune skip.
- RX signal detection controls, thresholds, filter controls, low/high frequency calibration codes, LOS mask count, and sigdet output overrides.
- Per-lane MPLLA/MPLLB disable and coarse tune controls.
- Firmware-facing memory/adaptation/calibration config and lane transceiver mode override fields.

The shared `SUPX` state controls common PHY support resources:

- Reference clock enable/source/range, bandgap enable, HDMI mode, support pre-HP override, global PHY reset, test powerdown/burnin, rtune request/acknowledge, and alternate low-power refclk selection.
- MPLLA/MPLLB enable, divider, HDMI clocking, VCO frequency, standby, calibration force, clock sync, fractional-N mode, SSC, PMIX, word-div2, and charge-pump parameters.
- Analog prescaler, RTUNE, bandgap/reference, analog test bus, MPLL override/reset/calibration, VREG, SPO, CP, DLL, bypass, and PLL tuning controls.

## Dependencies

This header depends on the C preprocessor and on downstream AMDGPU/DC code using the exact generated macro names. It likely pairs with DPCS 4.2.3 address definitions in neighboring `asic_reg/dpcs` headers. The macros are meaningful only when combined with register read/write helpers that know the base address, instance selection, and register width.

The repeated lane families depend on consistent naming across `RAWAONLANE1`, `RAWAONLANE2`, `RAWAONLANE3`, and `RAWAONLANEX`; code generators or consumers may derive names mechanically. The `SUPX` families depend on symmetry between MPLLA and MPLLB definitions, especially for divider, HDMI clock, override, SSC, fractional-N, ASIC mirror, CP, and analog control groups.

## Risks

- Because this is generated hardware ABI data, incorrect masks or shifts can silently corrupt hardware programming rather than causing compile-time failures.
- The chunk contains many reserved fields. Downstream code should preserve reserved bits unless hardware documentation explicitly permits writing them.
- Override-enable patterns are risky: setting value bits without the matching override enable may do nothing, while setting override enables incorrectly can bypass hardware control.
- Shared `SUPX` fields affect common PLL, reference clock, reset, bandgap, prescaler, and rtune resources; misuse can affect multiple lanes or links, not just one RAWAON lane.
- Multi-register fields such as SSC peak/stepsize and fractional-N components require consistent cross-register programming. Partial updates can leave transient invalid PLL state.
- `RAWAONLANEX` appears to be a generic or broadcast-style lane group. Consumers must distinguish it from concrete lane 1/2/3 fields to avoid programming the wrong instance.
- The first and last registers in this chunk are incomplete due to chunk boundaries, so any validation of field completeness must include neighboring chunks.

## Unresolved Cross-Chunk References

- Lines before 92426 contain the start of `DPCSSYS_CR4_RAWAONLANE1_DIG_FAST_FLAGS_2`, including the register comment and shifts for bits 0-4. This chunk begins at bit 5.
- Lines after 94917 contain the rest of `DPCSSYS_CR4_SUPX_ANA_MPLLB_CTR4`, including additional shifts and the reserved mask, followed by later MPLLB analog registers.
- Earlier chunks are needed for the beginning of the RAWAONLANE1 register group and any lane 0 or CR4 context preceding this range.
- Later chunks are needed for the completion of MPLLB analog controls and any subsequent SUPX/DPCS 4.2.3 mask definitions.
- Companion address headers are needed to map these field macros to actual MMIO register offsets and instances.
