# Chunk Research: chunk_c2460ceec3cc_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 27111-29615

## Scope

This chunk is a middle slice of the generated DCN 3.1.4 shift/mask header. It is data-only C preprocessor content: no functions, structs, enums, inline helpers, or executable statements are defined here. The visible API is a collection of `#define` constants that give bit shifts and masks for display hardware register fields.

The range starts inside the `CM2_CM_SHAPER_RAMA_REGION_4_5` macro group, continues through the end of the CM2 color-management shaper and 3D LUT groups, covers DC perf monitor 12, then switches to DPP3 register blocks: DPP top, CNVC config/cursor, DSCL scaler/output buffer, and a large part of CM3 color management. It ends mid-group in `CM3_CM_SHAPER_RAMB_REGION_30_31`, before the mask macros for that register appear.

## APIs And Data Defined

- The public API surface is roughly 2,117 visible `#define` lines named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros are intended to be paired with matching register offset macros from the DCN 3.1.4 offset header. The offset header identifies which MMIO register to access; this header identifies which bits within the register carry each field.
- The largest visible families are `CM2_*`, `CM3_*`, `CNVC_CFG3_*`, `CNVC_CUR3_*`, `DC_PERFMON12_*`, `DPP_TOP3_*`, and `DSCL3_*`. The macro prefixes identify display pipeline instances or shared block instances, for example CM2 for DPP2 color-management fields and CM3/CNVC3/DSCL3 for DPP3 fields.
- The chunk includes repeated RAM region definitions for piecewise-linear LUT programming. Region-pair registers such as `*_REGION_6_7`, `*_REGION_8_9`, and so on define low-region `LUT_OFFSET` at shift `0x0`, low-region `NUM_SEGMENTS` at `0xc`, high-region `LUT_OFFSET` at `0x10`, and high-region `NUM_SEGMENTS` at `0x1c`, with masks like `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- CM2 definitions in this range cover shaper RAM A/B region controls, shaper memory power controls/status, 3D LUT mode/index/data/read-write control, output normalization/offsets, and CM test debug index/data.
- `DC_PERFMON12_*` definitions cover performance counter selection, counted value type, hardware stop and counter-off selection, per-counter state selection, perfmon run/interrupt controls, interrupt status/ack bits for counters 0-7, and 64-bit counter value high/low split fields.
- DPP3 top definitions cover DPP control flags, soft reset, CRC values/control, and host read control.
- CNVC3 definitions cover surface pixel format, format conversion controls, floating-point conversion bias/scale, color keyer controls and channel values, alpha LUTs, pre-dealpha, pre-degamma, pre-realpha, and pre-CSC matrix coefficients for normal and B coefficient sets.
- CNVC cursor definitions cover cursor enable/mode, 2x magnification, pitch, lines-per-chunk, address-translation modes, color slots, and cursor floating-point scale/bias.
- DSCL3 definitions cover scaler coefficient RAM access, scaling mode and tap control, manual replication, horizontal/vertical scale ratios and filter initial phases for luma/chroma, black color, update/autocal, overscan, OTG blanking, recout/MPC sizing, line buffer format and memory controls/status, DSCL memory power controls/status, output buffer control, and output buffer memory power control.
- CM3 color-management definitions cover bypass/update-pending state, post-CSC mode and matrices, gamut-remap mode and matrices, bias fields, gamcor and blend gamma LUT control, RAM A/B start/end/base/slope/offset/region fields, HDR multiplier coefficient, memory power control/status, dealpha, coefficient format, shaper control/offset/scale/LUT/write-mask fields, and most CM3 shaper RAM A/B region fields through the chunk boundary.

## Control Flow

There is no runtime control flow in this chunk. The effective consuming flow is compile-time macro expansion followed by runtime MMIO access in other AMD display code:

1. A DCN 3.1.4 source file or register table includes this header and the matching offset/base header.
2. Register-access helper macros paste a register name and field name into these `__SHIFT` and `_MASK` constants.
3. Writers compute field values by shifting and masking before issuing MMIO writes; readers mask and shift MMIO register values back into field values.
4. Higher-level display logic uses those accesses to program color conversion, LUT loading, cursor conversion, scaler behavior, line-buffer/output-buffer power state, and perfmon counters.

Because this is generated hardware metadata, all behavioral impact is indirect. A wrong shift or mask can make otherwise correct consuming code program the wrong field, corrupt adjacent fields, miss a status bit, or fail to acknowledge an interrupt.

## State And Data Effects

- The chunk itself has no mutable C state and performs no I/O.
- Its constants describe mutable hardware state owned by display MMIO registers.
- Visible color-management state includes CM bypass/update-pending flags, post-CSC and gamut-remap modes, matrix coefficient fields, bias fields, degamma/gamma/blend-gamma modes, LUT indices/data, RAM region descriptors, shaper scales/offsets, and 3D LUT output controls.
- Visible scaler/CNVC/cursor state includes pixel format conversion, color keying, alpha/pre-CSC/pre-degamma/pre-realpha controls, cursor format/color/scale settings, scaler tap selection, filter ratios/init phases, overscan, viewport output sizing, black color, and line buffer/output buffer memory state.
- Visible power-management state includes CM2 and CM3 shaper/HDR 3D LUT memory controls plus DSCL3 line-buffer, DSCL, and output-buffer memory power force/disable/mode/state fields.
- Visible diagnostic state includes CM2 test debug access, DPP3 CRC control and CRC values, and DC perf monitor 12 counter state, run control, interrupt status/ack, and counter values.

## Dependencies

- This header depends on the generated register naming contract shared across AMD DCN headers. The macros are useful only when consumers use the exact same register and field tokens.
- The matching offset definitions for `dcn_3_1_4` are required to locate the MMIO registers; this chunk only defines bit positions and masks.
- Consumers are expected to be AMD DRM display code under `drivers/gpu/drm/amd/display`, especially DCN 3.1.4 resource/register-table code and block implementations for DPP top, CNVC, DSCL, CM, and perfmon.
- The macro values are normally consumed by register helper layers such as read/modify/write helpers, field-update macros, and generated register lists. Those consumers enforce the convention that `*_MASK` already contains the shifted field mask while `*__SHIFT` gives the right shift count.
- Hardware semantics depend on the DCN 3.1.4 ASIC register specification or generator input. The source database is not present in this chunk.

## Risks And Invariants

- Exact numeric fidelity is the main invariant. Shifts and masks must match the ASIC register map. A one-bit error can silently alter adjacent control bits or misread status.
- Macro names are part of the API. Token-pasting consumers break at compile time if register names, field names, or suffix conventions change.
- Repeated PWL region groups have a strict pair pattern. For each pair register, region N fields occupy low bits and region N+1 fields occupy high bits. Copying a field number, mask, or shift from the wrong pair would compile but program the wrong LUT region.
- The chunk boundaries are not semantically complete. Line 27111 is only the final mask from `CM2_CM_SHAPER_RAMA_REGION_4_5`, whose earlier shifts and masks are outside this chunk. Lines 29611-29615 start `CM3_CM_SHAPER_RAMB_REGION_30_31` but do not include its masks.
- Several fields use full-width or high-bit masks such as `0xFFFFFFFFL`, `0xFFFF0000L`, and `0x80000000L`; signedness and width assumptions must remain compatible with existing kernel macro usage.
- Status/ack fields in perfmon and memory-power registers are especially sensitive: using a write mask as an acknowledge bit or reading a stale current-mode field can change synchronization behavior in consumers.
- Generated formatting looks repetitive, but duplication is intentional across pipeline instances and RAM banks. Deduplication or manual consolidation would remove the macro names that downstream code expects.

## Unresolved Cross-Chunk References

- The preceding chunk is needed to see the complete `CM2_CM_SHAPER_RAMA_REGION_4_5` definition that this range begins within.
- The following chunk is needed for the rest of `CM3_CM_SHAPER_RAMB_REGION_30_31`, subsequent `CM3_CM_SHAPER_RAMB_REGION_32_33`, CM3 memory power/3D LUT fields, and later blocks in the same header.
- Offset/base-index definitions are outside this file chunk, so absolute MMIO addresses and register instance placement cannot be verified here.
- The actual read/write/update code paths that consume these masks are outside the chunk; this report infers usage from generated AMD DCN register-header conventions.
- The hardware generator input or ASIC documentation that explains reserved bits, legal enum values, and field side effects is not visible in this source range.
