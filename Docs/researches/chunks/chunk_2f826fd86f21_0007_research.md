# Chunk Research: chunk_2f826fd86f21_0007

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 15003-17543

## Scope

This chunk is a generated AMD DCN 3.6.0 register shift/mask header fragment. It contains preprocessor constants only: no C functions, structs, enums, storage, or executable control flow. The visible API is the set of `#define` names for register field shifts (`__SHIFT`) and masks (`_MASK`) used by AMDGPU display code to pack, update, and read hardware register fields.

The chunk contains 2115 `#define` entries and 402 comment/header lines. It starts in the middle of the `CM1_CM_GAMCOR_RAMB_REGION_20_21` field block and ends in the middle of the `CM3_CM_GAMCOR_RAMB_REGION_16_17` field block.

## API Surface

The macro naming convention is consistent across the chunk:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for the field.
- `<REGISTER>__<FIELD>_MASK` gives the pre-shifted bit mask for the field.
- Register prefixes identify display pipe/instance families, such as `CM1`, `DPP_TOP1`, `DC_PERFMON12`, `CNVC_CFG2`, `CNVC_CUR2`, `DSCL2`, `CM2`, `DPP_TOP2`, `DC_PERFMON13`, `CNVC_CFG3`, `CNVC_CUR3`, `DSCL3`, and `CM3`.

The chunk covers these visible register domains:

- Tail of `CM1` color management gamma correction RAM B region metadata, then CM1 HDR multiplier, memory power, dealpha, coefficient format, test/debug, and DPP CRC value registers.
- `DPP_TOP1` control, soft reset, CRC control, and host read rate fields for DPP instance 1.
- `DC_PERFMON12` performance counter and performance monitor control/value fields for DPP instance 1 perf monitoring.
- Full visible `CNVC_CFG2` format conversion controls, FP bias/scale, color keyer, alpha LUT, pre-dealpha, pre-CSC matrix, coefficient format, pre-degamma, and pre-realpha fields.
- `CNVC_CUR2` cursor0 control/color/FP scale-bias fields.
- `DSCL2` scaler/filter, viewport/output sizing, line buffer, memory power, output buffer, and timing/overscan related fields.
- Large `CM2` color management block including post-CSC matrices, gamut remap matrices, bias, gamma correction LUT control/data, RAMA/RAMB endpoints, offsets, region descriptors, HDR multiplier, memory power, dealpha, coefficient format, test/debug, and CRC values.
- `DPP_TOP2` and `DC_PERFMON13` equivalents for DPP instance 2.
- `CNVC_CFG3`, `CNVC_CUR3`, and `DSCL3` equivalents for DPP instance 3.
- Beginning of `CM3` color management, through part of gamma correction RAMB region descriptors.

## Control Flow

There is no runtime control flow in this chunk. The macros are compile-time constants consumed by other display driver code. Effective control flow is indirect: callers combine these masks and shifts with register write/read helpers, usually to perform read-modify-write operations, set indexed LUT state, poll update-pending/status fields, or program hardware blocks in a sequence defined outside this header.

Important sequencing implied by field names but not implemented here:

- `*_UPDATE_PENDING` fields appear for CNVC, DSCL, and CM blocks and likely participate in hardware programming synchronization.
- `*_MEM_PWR_CTRL` and `*_MEM_PWR_STATUS` fields imply force/disable/status sequences for gamma correction, DSCL LUT/LB groups, and OBUF memories.
- `*_LUT_INDEX`, `*_LUT_DATA`, and `*_LUT_CONTROL` fields imply indexed gamma LUT programming sequences.
- Perfmon interrupt/status/ack fields imply interrupt clear and counter lifecycle handling outside this file.

## State Represented

The constants describe hardware register state for display pipeline instances rather than software state.

Major state categories visible in this chunk:

- Color management state: post-CSC and gamut-remap coefficient matrices, matrix B variants, bias registers, HDR multiplier, coefficient format selection, dealpha, gamma correction mode, gamma LUT access, RAMA/RAMB region metadata, offsets, start/end base/slope fields, and CM CRC values.
- Converter state: surface pixel format, alpha plane enable, format expansion/conversion/bypass, clamp behavior, channel crossbar, floating-point scale/bias, color key ranges, alpha lookup values, pre-dealpha, pre-CSC, pre-degamma, and pre-realpha.
- Cursor state: cursor enable, expansion, pixel inversion, ROM enable, mode, pixel alpha modulation, update-pending, two cursor color registers, and FP scale/bias.
- Scaler state: coefficient RAM tap select/data, scaler mode, tap counts, 2-tap hardcode/sharp controls, manual replication, horizontal/vertical luma and chroma scale ratios/initial phases, black color, update/autocal state, overscan, OTG blanking, recout/MPC sizes, line-buffer format/memory partitioning/counters, DSCL memory power, and output buffer control/power.
- Top-level DPP state: clock enables/gating disables, soft resets for CNVC/DSCL/CM/OBUF, CRC source/format/stereo/interlace controls, and host read rate control.
- Perfmon state: event selection, counted value mode, run/stop/counter-off behavior, active/status bits, interrupt status/ack bits, high/low value reads, read select fields, and monitor state.

## Dependencies

This header fragment depends on the generated register naming contract shared by AMD display code:

- Matching register address definitions are expected in companion generated headers, commonly `dcn_3_6_0_offset.h` or related address headers. This chunk provides bit positions and masks, not register addresses.
- Consumers likely use AMDGPU/DC register helper macros that expect the `REG__FIELD__SHIFT` and `REG__FIELD_MASK` naming scheme.
- The instance suffixes must line up with per-pipe register address macros from neighboring generated files. For example, `CM2_*` masks are only meaningful when paired with `CM2_*` addresses; `DC_PERFMON13_*` belongs with the corresponding perfmon address block.
- Correct behavior also depends on field value encodings from hardware documentation or generated enum headers; this chunk gives bit ranges but not semantic enum values.

## Risks

- Because this is generated hardware metadata, manual edits are high risk. A one-bit mask or shift error would silently program the wrong hardware field.
- Several masks occupy high bits, including interrupt/status/ack fields and full-width value fields. Callers must use unsigned 32-bit arithmetic and avoid sign-extension assumptions.
- Many register families are repeated across instances with near-identical layouts. Copy/paste or generated-prefix mistakes can compile cleanly while targeting the wrong display pipe.
- The chunk boundaries split two register blocks. Any analysis or tooling that treats the chunk as standalone must account for missing adjacent shift/mask partners.
- `_CURRENT`, `_RD`, `_STATUS`, and `_ACK` fields may have read-only, write-one-to-clear, or hardware-latched behavior, but access semantics are not encoded here.
- Region descriptors for `GAMCOR_RAMA` and `GAMCOR_RAMB` use repeated LUT offset and segment-count fields. Incorrect region counts or offsets can corrupt gamma programming while still matching the mask shape.

## Unresolved Cross-Chunk References

- Lines 15003-15006 are the mask half of `CM1_CM_GAMCOR_RAMB_REGION_20_21`; its comment and `__SHIFT` definitions are before this chunk.
- The earlier `CM1_CM_GAMCOR_RAMB_REGION_0_1` through `18_19` definitions, RAMB start/end/offset definitions, and likely RAMA definitions are outside this chunk and are needed to understand the complete CM1 gamma correction table layout.
- Lines 17540-17543 start `CM3_CM_GAMCOR_RAMB_REGION_16_17` but include only three `__SHIFT` entries. The remaining shift for region 17 segment count and all masks for regions 16 and 17 are in the next chunk.
- The remainder of the `CM3_CM_GAMCOR_RAMB_REGION_*` series after region `16_17`, plus CM3 HDR/memory/dealpha/test/debug/CRC tail registers, are expected after this chunk.
- Register address macros, reset values, access permissions, and enum encodings are outside this file fragment and must be resolved from companion generated headers or hardware documentation.
