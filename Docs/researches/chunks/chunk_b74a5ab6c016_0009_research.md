# Chunk Research: chunk_b74a5ab6c016_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`  
Line range: 20203-22666

## Scope

This chunk is a generated AMD DCN 4.1.0 register shift/mask header slice. It contains preprocessor constants for MPCC MCM register fields, mostly for color-management blocks attached to MPCC instances 0, 1, and the beginning of instance 2. There is no executable C in this range; the functional surface is the compile-time API of `*_SHIFT` and `*_MASK` macros consumed by AMD display register helpers.

The range contains 2,071 `#define` entries: about 1,034 shift definitions and 1,049 mask definitions. The source line range starts inside `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31` and ends on the comment for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33`, before that register's field macros.

## Register API Surface

The exported API is a set of macro names with this shape:

- `MPCC_MCM<n>_<REGISTER>__<FIELD>__SHIFT`, giving the field bit offset.
- `MPCC_MCM<n>_<REGISTER>__<FIELD>_MASK`, giving the 32-bit field mask.

Visible register families include:

- Tail of `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31` and complete `REGION_32_33`, covering shaper RAMB exponential region LUT offsets and segment counts.
- `MPCC_MCM0` 3D LUT control/data registers: `3DLUT_MODE`, `3DLUT_INDEX`, `3DLUT_DATA`, `3DLUT_DATA_30BIT`, `3DLUT_READ_WRITE_CONTROL`, output normalization, RGB output offset/scale, fast-load select, and fast-load status.
- `MPCC_MCM0` and `MPCC_MCM1` 1D LUT controls: mode/select/current-state fields, LUT index/data, LUT write/read/host/config controls, RAMA/RAMB start/end/slope/base/offset registers, and paired region registers `0_1` through `32_33`.
- `MPCC_MCM0` and `MPCC_MCM1` gamut remap controls: first and second remap coefficient formats, modes/current modes, and matrix coefficient pairs `C11..C34` for bank `A` and bank `B`.
- `MPCC_MCM0` and `MPCC_MCM1` memory power control fields for shaper, 3D LUT, and 1D LUT memories: force, disable, low-power mode, and state fields.
- Full `MPCC_MCM1` shaper block: shaper control, RGB offsets, scales, LUT index/data/write controls, RAMA/RAMB start/end controls, and paired region registers `0_1` through `32_33`.
- Beginning of `MPCC_MCM2`: shaper control and RAMA/RAMB region macros, 3D LUT registers, 1D LUT control/data/control registers, and 1D LUT RAMA start/end/offset/region macros through `REGION_30_31`.

Common field packing patterns:

- Paired region registers usually pack even-region LUT offset at shift `0x0`, even-region segment count at `0xc`, odd-region LUT offset at `0x10`, and odd-region segment count at `0x1c`, with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- RGB start-control registers pack an 18-bit start value at shift `0x0` and a start segment at `0x14`, commonly masked by `0x0003FFFFL` and `0x07F00000L`.
- 1D LUT end-control registers split base/end/slope values across `END_CNTL1_*` and `END_CNTL2_*`; `END_CNTL2_*` uses low 16 bits for end and high 16 bits for slope.
- Gamut remap coefficient pair registers pack two 16-bit coefficients in low and high halves.
- Memory power control packs shaper, 3D LUT, and 1D LUT power controls/states across bits 0-29.

## Control Flow

There is no direct runtime control flow in this chunk. Downstream control flow is created by macro expansion in the AMD display code:

- DCN401 sources include `dcn_4_1_0_sh_mask.h` along with the matching `dcn_4_1_0_offset.h`.
- Resource setup initializes MPC register shift/mask structs from these macros through `SF(...)`/field-list macros.
- Runtime register helpers such as `REG_SET`, `REG_UPDATE`, `REG_UPDATE_2`, `REG_SET_4`, `REG_GET`, and `REG_WAIT` use the populated shift/mask tables to program hardware fields.
- Color programming code in `display/dc/mpc/dcn32/dcn32_mpc.c` uses these MPCC MCM fields for 1D LUT RAM selection/loading, shaper LUT programming, gamut remap setup, and memory power transitions.

The macro naming deliberately uses `MPCC_MCM0` in many shared field-list declarations even when runtime code indexes per-instance register arrays. The instance-specific copies visible here (`MPCC_MCM1`, `MPCC_MCM2`) must remain bit-layout-compatible with the generic field/mask structs.

## State

The chunk describes hardware state layout, not C variables. The state represented by these bitfields includes:

- Active/current modes for shaper, 3D LUT, 1D LUT, and gamut remap blocks.
- RAM bank selection and double-buffering state for LUT programming (`RAMA`/`RAMB`, select/current fields, write masks, read selectors, host selection).
- LUT payload index/data paths for 1D and 3D LUT uploads.
- Piecewise-linear region metadata: per-region LUT offsets, segment counts, start/end points, slopes, bases, and per-channel offsets.
- Gamut remap coefficient banks for first and second MPCC MCM remap matrices.
- Memory power control state for shaper, 3D LUT, and 1D LUT memories.
- Fast-load select/done/underflow status for MPCC MCM 3D LUT loading.

## Dependencies

Key local dependencies visible or implied by the chunk:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h` supplies matching register addresses and base indices; this chunk only supplies field positions.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn401/dcn401_resource.c` includes this header and initializes DCN401 MPC register/field tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.h` and `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn401/dcn401_mpc.h` define the field-list macros that select many of these MPCC MCM fields.
- `sources/linux/drivers/gpu/drm/amd/display/dc/mpc/dcn32/dcn32_mpc.c` contains the runtime register programming paths that consume the shift/mask values for LUT, shaper, gamut, and power operations.
- The generated header must stay synchronized with other DCN 4.1.0 ASIC register headers and with related generation output for offsets, masks, and base indices.

## Risks And Edge Cases

- The chunk begins mid-register at line 20203. The first three macros are only the mask tail of `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31`; its comment and shift macros are in the previous chunk. A per-file merge must join these boundaries before drawing conclusions about the whole register.
- The chunk ends on a comment for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` without its field macros. Consumers such as `dcn32_mpc.c` expect `REGION_32_33` as a region end register, so the next chunk is needed for the complete MPCC_MCM2 1D LUT RAMA definition.
- Many field layouts are repeated across MPCC instances. A single wrong copied mask or shift would compile cleanly but write the wrong hardware bits at runtime.
- Some field names end in `_MASK`, for example `MPCC_MCM_3DLUT_WRITE_EN_MASK` and `MPCC_MCM_1DLUT_LUT_WRITE_COLOR_MASK`. Their generated mask macros therefore contain `MASK_MASK`, which is intentional but easy to mishandle in scripts or manual reviews.
- Banked LUT controls require correct `RAMA`/`RAMB` selection and current-state reads. A mismatch between select fields and region-table masks can program the inactive bank or expose partially loaded color tables.
- Memory power-control masks are used in wait/update sequences. Incorrect force/disable/state bit positions could hang a wait loop or leave color memories powered down while later LUT programming assumes them active.
- Cross-generation comparison shows similar fields in other DCN headers, but DCN 4.1.0 must be treated as authoritative for DCN401; copying values from DCN 4.2 or DCN 3.x would be unsafe without ASIC documentation or generated-source validation.

## Unresolved Cross-Chunk References

- Earlier lines before 20203 contain most of the `MPCC_MCM0` shaper definitions, including the beginning of `SHAPER_RAMB_REGION_30_31`.
- Lines after 22666 contain the missing macros for `MPCC_MCM2_MPCC_MCM_1DLUT_RAMA_REGION_32_33` and the following `MPCC_MCM2` 1D LUT RAMB, gamut remap, memory power, and fast-load blocks.
- Other chunks in this same source file define MPCC MCM instances beyond the visible `0..2` subset and non-MPCC DCN register families.
- Complete behavior requires the matching offset header and the DCN401 resource/MPC field-list initialization, which are outside this oversized source-file chunk.
