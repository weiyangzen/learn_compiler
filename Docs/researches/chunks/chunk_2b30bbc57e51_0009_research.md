# Chunk Research: chunk_2b30bbc57e51_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 19876-22383

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: each `#define` names a hardware register field and gives either the field bit offset through a `__SHIFT` macro or the field bit coverage through a `_MASK` macro. There are no functions, structs, enums, inline helpers, or executable statements in this range.

The chunk starts mid-register at the mask-only tail of `CM2_CM_SHAPER_RAMB_END_CNTL_G`, continues through the rest of the DPP2 color-management shaper/3DLUT/debug field definitions, covers the DPP2 perfmon13 tail, then enters the DPP3 register instance. The DPP3 instance includes top-level DPP control, CNVC format/conversion/cursor fields, DSCL scaler and line-buffer fields, a large CM3 color-management block, and the beginning of DC perfmon14. The range ends inside `DC_PERFMON14_PERFMON_CNTL`, after only the first two shift definitions for that register.

## APIs And Data Defined

- Defines 2,118 visible register-field macros, all intended as compile-time constants for AMD display register accessors.
- Uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with register grouping comments such as `//CM3_CM_GAMCOR_CONTROL` and address-block comments separating hardware sub-blocks.
- Completes the visible tail of DPP2 CM2 shaper RAM B region metadata: `CM2_CM_SHAPER_RAMB_REGION_0_1` through `CM2_CM_SHAPER_RAMB_REGION_32_33`, with LUT offset and segment-count fields for paired exponential regions. It also defines CM2 shaper/HDR 3DLUT memory power control/status, 3DLUT mode/index/data/read-write/out-normalization/out-offset fields, and CM2 test debug index/data fields.
- Defines `DC_PERFMON13` fields for the DPP2/DC perfmon block: counter control, counter control2, eight-lane counter state selection, perfmon run/report control, current-value interrupt status/acknowledge/mask fields, and high/low counter value registers.
- Defines `DPP_TOP3` control fields for DPP3: DPP clock enable, underflow mode/status/clear, alpha/force controls, soft reset, CRC values and CRC control fields, and host-read control.
- Defines `CNVC_CFG3` conversion fields: surface pixel format, alpha plane enable, expansion modes, gamut/remap and CSC bypass/update controls, output clamp, crossbar selection, fixed-point conversion bias/scale, color keyer controls and channel values, alpha 2-bit LUT, pre-dealpha, pre-CSC matrix A/B coefficients, coefficient format, pre-degamma, and pre-realpha.
- Defines `CNVC_CUR3` cursor fields for cursor0 enable/control, mode, 2x magnification, pitch, line-per-chunk, color constants, and floating-point scale/bias.
- Defines `DSCL3` scaler fields: coefficient RAM tap select/data, scaler mode/tap control, DSCL control and two-tap control, manual replication, horizontal/vertical scale ratios and initial phases for luma/chroma/bottom, black color, update/autocal, overscan, OTG blanking, recout/MPC dimensions, line-buffer data format, line-buffer memory control/status, v counter, DSCL memory power control/status, OBUF control, and OBUF memory power control.
- Defines the main `CM3` color-management register field surface: control, post-CSC matrices A/B, gamut remap matrices A/B, bias, gamcor controls and LUT access, blend-gamma controls and LUT access, HDR multiplier coefficient, memory power controls/status, dealpha/coefficient format, shaper control/offset/scale/LUT write enable, shaper RAM A/B region programming, 3DLUT programming, and CM3 test debug fields.
- Defines repeated LUT segment metadata for `CM3_CM_GAMCOR_RAMA`, `CM3_CM_GAMCOR_RAMB`, `CM3_CM_BLNDGAM_RAMA`, `CM3_CM_BLNDGAM_RAMB`, `CM3_CM_SHAPER_RAMA`, and `CM3_CM_SHAPER_RAMB`. These use the same paired-region pattern: region pairs `0_1` through `32_33`, each with two LUT offsets and two segment-count fields.
- Starts the DPP3/DC perfmon14 block with `DC_PERFMON14_PERFCOUNTER_CNTL`, `DC_PERFMON14_PERFCOUNTER_CNTL2`, `DC_PERFMON14_PERFCOUNTER_STATE`, and the first two `DC_PERFMON14_PERFMON_CNTL` shift definitions.

## Control Flow

There is no direct control flow in this chunk. The preprocessor constants become part of the compile-time API consumed by AMDGPU display code.

The implied runtime flow is external to this file:

- DCN 3.0.2-specific display code selects matching register address and field headers for the active ASIC.
- Register helper macros or inline accessors combine an offset macro from a companion offset header with the `__SHIFT` and `_MASK` constants from this header.
- Higher-level display paths program DPP3 CNVC, cursor, DSCL, and CM registers during plane setup, color pipeline setup, scaling setup, cursor programming, memory power sequencing, diagnostics, and performance monitoring.
- Read paths use the same masks/shifts to decode status fields such as underflow, memory-power state, current LUT mode, counter active state, CRC values, v counters, and perfmon interrupt status.

## State And Data Effects

- This chunk declares no storage and mutates no software state by itself.
- The constants indirectly control MMIO state when consumed by register programming code. A correct field value must be shifted by its `__SHIFT` value and constrained by its `_MASK`.
- The visible state domains are hardware-facing: DPP3 pixel conversion and cursor controls, scaler ratios/phases and line-buffer power, color-management LUTs and matrix coefficients, CM/shaper/HDR 3DLUT memory power, test debug registers, and perfmon counter state.
- Several registers expose control/status or status/clear pairs. Examples include DPP underflow status/clear fields, DSCL/CM memory power force/disable/status fields, LUT current-mode fields, perfmon active/int/ack fields, and debug write-enable fields.
- Many color fields are split across two packed values in a 32-bit register, such as C11/C12 matrix coefficient pairs, offset/scale pairs, LUT data0/data1 pairs, and paired LUT region offset/segment fields.
- The repeated instance suffixes are semantically important. `CM2_*` and `DC_PERFMON13_*` relate to a DPP2-oriented block visible at the start, while `DPP_TOP3_*`, `CNVC_CFG3_*`, `DSCL3_*`, `CM3_*`, and `DC_PERFMON14_*` are DPP3-oriented blocks.

## Dependencies

- Depends on companion register offset definitions for the same DCN 3.0.2 registers, typically in adjacent generated AMD ASIC register headers. This chunk gives field positions, not MMIO addresses.
- Depends on AMD display register accessor macros that expect paired shift/mask names generated from register and field identifiers.
- Depends on the hardware register database that generated the field names and constants. The header does not encode legal enumerated values, reset values, access permissions, side effects, or sequencing requirements.
- Depends on consumers preserving the generated C preprocessor names exactly. Renaming a macro breaks compile-time register accessor expansion even if the numeric value is unchanged.
- Depends on 32-bit register packing assumptions. Masks such as `0xFFFF0000L`, `0xE0000000L`, and `0xFFFFFFFFL` require consumers to use appropriate unsigned-width handling when composing or extracting fields.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A typo can compile successfully while programming the wrong register bits at runtime.
- Each complete field should have both a `__SHIFT` macro and a `_MASK` macro. This chunk has intentional boundary exceptions at the start and end because the requested line range cuts through logical register blocks.
- Repeated generated blocks must stay structurally synchronized unless the hardware specification intentionally diverges them. The chunk shows strong repetition across RAM A/RAM B, gamcor/blend/shaper, and region pair groups.
- Packed coefficient, LUT, and region registers are sensitive to field-width mistakes. Wrong masks or shifts can corrupt CSC/gamut matrices, gamma curves, blend gamma, shaper curves, 3DLUT contents, or HDR normalization.
- Memory power and clock/underflow controls are behaviorally sensitive. Incorrect use can leave display sub-block memories disabled, force memory power unexpectedly, mask underflow conditions, or clear diagnostic state unexpectedly.
- Perfmon fields are split between counter selection, count type, run enable, count-off, interrupt, active status, and counter value registers. Misaligned fields can produce misleading diagnostics without a compile-time failure.
- The register comments are part of the generated organization but not C symbols. Callers rely on the `#define` names, not the comments, so comments alone cannot prove field completeness.

## Unresolved Cross-Chunk References

- Lines before 19876 contain the beginning of `CM2_CM_SHAPER_RAMB_END_CNTL_G`; this chunk only sees its final two mask macros and cannot verify the matching shift definitions in isolation.
- Lines before this range also contain earlier CM2, DPP2, and perfmon13 definitions needed to understand the complete DPP2 register instance layout.
- Lines after 22383 contain the rest of `DC_PERFMON14_PERFMON_CNTL` and likely additional perfmon14 current-value, high/low, and interrupt fields. The current chunk stops after `PERFMON_STATE__SHIFT` and `PERFMON_RPT_COUNT__SHIFT`.
- Companion offset headers and the generated register-address definitions for all named registers are outside this chunk.
- Driver call sites that consume these macros are outside this header range, so exact programming sequences for DPP3 color setup, scaler setup, cursor setup, LUT upload, memory power transitions, debug writes, and perfmon use remain cross-file references.
- Legal value meanings for fields such as pixel format, expansion mode, crossbar selection, CSC mode, LUT mode, tap selection, memory power state, counter event selection, and run-enable mode are not defined in this chunk and must be resolved from hardware documentation or higher-level AMD display enum mappings.
