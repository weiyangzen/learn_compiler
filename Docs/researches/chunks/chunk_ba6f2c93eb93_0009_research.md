# Chunk Research: chunk_ba6f2c93eb93_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_1_sh_mask.h`
Line range: 19940-22471

## Scope

This chunk is generated AMD DCN 3.0.1 register shift/mask metadata. It contains no functions, data objects, or executable control flow. Its effective API is the C preprocessor namespace of `#define` constants used by AMDGPU DC display code to pack, unpack, program, and poll hardware register fields.

The line range starts in the middle of the `CM3` color-management register block and ends in the middle of the `DPG3_DPG_OFFSET_SEGMENT` register group. Within the requested range there are 2,116 `#define` lines covering 362 visible register groups.

## APIs

- `CM3` color-management masks and shifts dominate the first part of the chunk. The visible groups cover the tail of post-CSC bank B matrix coefficients, gamut-remap control and A/B coefficient banks, output bias values, gamma correction (`GAMCOR`) LUT controls, blend-gamma (`BLNDGAM`) LUT controls, HDR multiplier, memory power control/status, de-alpha, coefficient format, shaper controls/LUTs, 3D LUT controls/data, output normalization/offsets, and test/debug index/data.
- `CM3_CM_GAMCOR_*`, `CM3_CM_BLNDGAM_*`, and `CM3_CM_SHAPER_*` define paired `RAMA`/`RAMB` bank fields. They expose start, slope, base, end, offset, and repeated region descriptor fields for regions `0_1` through `32_33`, with repeated blue/green/red channel variants where applicable.
- The `dce_dc_dpp3_dispdec_dpp_dcperfmon_dc_perfmon_dispdec` address block exposes `DC_PERFMON13_*` masks and shifts for one display performance monitor instance. It includes performance counter control, secondary control, per-counter state selector bits, perfmon global control, interrupt/status/ack fields, current-value high/low fields, and selectable high/low readback registers.
- The `dce_dc_opp_fmt0/1/2/3_dispdec` address blocks expose formatter instance metadata for pipes 0 through 3. Each instance has the same field layout for component clamps, dynamic expansion, formatter control, bit-depth/truncation/dithering controls, random seeds and channel offsets, clamp color format, side-by-side stereo width, 4:2:0 memory power controls, and 4:2:2 edge control.
- The `dce_dc_opp_dpg0/1/2/3_dispdec` address blocks expose display pattern generator fields. Instances 0 through 2 are complete in this chunk and include control, ramp, dimensions, RGB/YCbCr color registers, offset/segment, and double-buffer status. Instance 3 is partial: it includes control through the two `DPG_OFFSET_SEGMENT` shift definitions, while the masks and status fields continue after the requested range.
- The `dce_dc_opp_oppbuf0/1/2_dispdec` address blocks expose OPP buffer active width, segmentation, overlap, pixel repetition, double-buffer pending, 3D vertical active-space/dummy data, and padded-pixel count fields.
- The `dce_dc_opp_opp_pipe0/1/2_dispdec` address blocks expose OPP pipe clock enable/on and digital-bypass fields.
- The `dce_dc_opp_opp_pipe_crc0/1/2_dispdec` address blocks expose pipe CRC control, mask, and result fields for A/R/G/B/C channels, including one-shot pending, continuous enable, stereo/interlace modes, pixel selection, and source selection.

## Control Flow

There is no runtime branch or call flow in this chunk. The only ordering is preprocessor ordering:

1. Continue the `CM3` color-management block from post-CSC bank B coefficient fields.
2. Define `CM3` gamut-remap, bias, gamma correction, blend gamma, shaper, 3D LUT, memory power, and debug field constants.
3. Switch to the `DC_PERFMON13` address block and define performance monitor field constants.
4. Emit repeated OPP pipe-instance blocks for formatter, display pattern generator, OPP buffer, OPP pipe control, and pipe CRC instances 0, 1, and 2.
5. Begin the same formatter and display pattern generator sequence for instance 3, ending mid-register at `DPG3_DPG_OFFSET_SEGMENT`.

Consumers provide actual control flow by selecting registers from companion offset headers, combining these shift/mask constants with field values, and issuing hardware register reads or writes through AMDGPU DC register helper macros.

## State And Data Effects

- This header does not allocate state or mutate memory by itself.
- The constants encode hardware state layout: each `__SHIFT` identifies the bit position for a named field and each `__MASK` identifies the field width and location inside a 32-bit register.
- Many fields are writable programming state, including color matrices, gamut-remap modes, LUT indices/data, LUT bank selection, formatter pixel encoding/dithering/clamping controls, DPG pattern parameters, OPP buffer segmentation, and pipe CRC enable/mode fields.
- Several fields are readback or status state, including `*_CURRENT` mode fields, memory power status fields, double-buffer pending bits, pipe CRC result fields, performance counter state/active/status fields, and perfmon current-value/readback fields.
- LUT-related fields imply indexed or banked programming protocols: host code must program index/control registers, write data, select RAM A/B banks, and handle current/pending status outside this header.

## Dependencies

- Depends on inclusion by C sources or generated register tables that need DCN 3.0.1 field masks. This chunk is useful only together with companion register offset/base headers, especially the matching `dcn_3_0_1_offset.h`-style definitions for actual register addresses.
- Depends on AMDGPU/DC helper macros that conventionally consume `REG_FIELD`, `REG_SET`, `REG_UPDATE`, or equivalent shift/mask naming patterns. Those helpers are outside this line range.
- The `CM3`, `FMTn`, `DPGn`, `OPPBUFn`, `OPP_PIPEn`, `OPP_PIPE_CRCn`, and `DC_PERFMON13` prefixes must match hardware block instance naming in other generated headers and driver register lists.
- The constants depend on hardware documentation or generation scripts for DCN 3.0.1. There is no validation logic here to ensure masks and shifts match silicon behavior.

## Risks And Invariants

- This file is generated register metadata; manual edits are high risk because one wrong mask or shift silently corrupts hardware programming.
- The chunk starts inside a logical register family. The preceding `CM3_CM_POST_CSC_B_C11_C12` and `CM3_CM_POST_CSC_B_C13_C14` fields are outside the requested range, so any merged analysis must not treat the visible post-CSC bank B fields as a complete matrix.
- The chunk ends before `DPG3_DPG_OFFSET_SEGMENT` masks and `DPG3_DPG_STATUS` are included. Instance 3 should not be considered complete from this chunk alone.
- Repeated instance blocks must remain bit-compatible across `FMT0`-`FMT3`, `DPG0`-`DPG3`, `OPPBUF0`-`OPPBUF2`, `OPP_PIPE0`-`OPP_PIPE2`, and `OPP_PIPE_CRC0`-`OPP_PIPE_CRC2`. Divergence in a repeated block may indicate either a real hardware difference or a generation error.
- Field names ending in `_CURRENT`, `_STATUS`, `_PENDING`, `_ACTIVE`, `*_RESULT*`, or interrupt status/ack fields likely have read-only, write-one-to-clear, or timing-sensitive semantics in hardware. The header exposes bit positions only; access semantics must be checked in driver code or hardware documentation.
- Several masks use the high bit range of 32-bit registers, such as dither/FRC selectors and perfmon interrupt fields. Consumers must use unsigned 32-bit operations to avoid sign-extension mistakes.
- Banked LUT programming is sensitive to ordering and double buffering. `*_LUT_INDEX`, `*_LUT_DATA`, `*_LUT_CONTROL`, RAM A/B region descriptors, and current mode fields must be coordinated by driver logic outside this header.
- The `DC_PERFMON13` fields expose counter enable, restart, interrupt, off-mask, and selector controls; incorrect programming can affect diagnostics or produce misleading performance data, even though it should not alter display output directly.

## Unresolved Cross-Chunk References

- The full `CM3` address block declaration and earlier `CM3` register groups are in previous lines. This chunk starts at line 19940 after the first two post-CSC bank B coefficient-pair registers.
- The masks for `DPG3_DPG_OFFSET_SEGMENT`, `DPG3_DPG_STATUS`, and the following `OPPBUF3` address block are after line 22471.
- Actual register addresses, block base indices, and register-list structs are not present in this mask header slice.
- Driver code that consumes these macros is outside the chunk, so write ordering, locking, double-buffer update sequencing, LUT upload protocols, and status polling behavior remain cross-file references.
- Generation provenance is outside the chunk. If the project tracks generated-register sources, those scripts or source tables are needed to verify whether the repeated instance patterns are intentional.
