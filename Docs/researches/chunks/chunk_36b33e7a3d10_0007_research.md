# Chunk Research: chunk_36b33e7a3d10_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 15153-17713

## Scope

This chunk is part of a generated AMD DCN 4.1.0 register shift/mask header. It contains 2,111 preprocessor constants and no functions, structs, enums, storage definitions, or executable statements. The exported surface is the set of `#define` macros naming register bit-field shifts and masks for DPP2/DPP3 color/scaler/top blocks, MPC MPCC blocks, MPC global configuration/status, and the beginning of MPCC OGAM0.

The chunk starts in the middle of the `CM2_CM_GAMCOR_RAMA_REGION_*` gamma-correction region table and ends in the middle of `MPCC_OGAM0_MPCC_OGAM_RAMA_*` definitions. Both boundaries require adjacent chunks for complete register-family coverage.

## APIs and Register Macro Surface

The public API is macro-only. Each register field appears as one or both of:

- `<REGISTER>__<FIELD>__SHIFT`
- `<REGISTER>__<FIELD>_MASK`

Driver code normally combines these with register address macros from the matching `dcn_4_1_0_offset.h` file and AMD register helpers/macros such as `REG_SET`, `REG_UPDATE`, `REG_GET`, or generated register lists elsewhere in the DCN driver. This header itself only supplies bit positions and masks.

Major macro families visible in this chunk:

- `CM2_CM_GAMCOR_*`: the tail of DPP2 color-management gamma correction. Visible fields finish RAM A region pairs 18-33, define full RAM B start/end/slope/base/offset controls, RAM B region pairs 0-33, HDR multiplier coefficient, CM memory power control/status, dealpha, and coefficient format fields.
- `DPP_TOP2_*`: DPP2 top-level control, reset, CRC values/control, and host-read control.
- `CNVC_CFG3_*`: DPP3 converter configuration, including surface pixel format, format control, floating-point conversion bias/scale, color-keyer controls and color channels, alpha 2-bit LUT, pre-dealpha, pre-CSC matrix A/B coefficients, pre-degamma, and pre-realpha.
- `CM_CUR3_*`: DPP3 cursor color-management controls, cursor color registers, FP scale/bias, matrix mode, and A/B cursor matrix coefficient banks.
- `DSCL3_*`: DPP3 display scaler setup. This is the largest single family in the chunk and covers coefficient RAM addressing/data, scaler mode/taps/ratios/init values, chroma and luma paths, overscan, OTG blanking, recout/MPC dimensions, line-buffer data and memory controls, DSCL/OBUF memory power state, EASF sharpening/ring estimation/bilateral filter controls, and ISHARP mode/delta/noise/PWL controls.
- `CM3_CM_*`: DPP3 color-management post-CSC, bias, gamma-correction LUT access/control, RAM A and RAM B gamma region programming, HDR multiplier, CM memory power, dealpha, and coefficient format fields.
- `DPP_TOP3_*`: DPP3 top-level control, soft reset, CRC values/control, and host-read control.
- `MPCC0_*` through `MPCC3_*`: four repeated MPC blending/compositor channel blocks, each with top/bottom input select, OPP id, MPCC blend control, stereo/multiplex control, update-lock select/status, top and bottom gains, movable CM location, background color, OGAM memory power control, and idle/busy/disabled status.
- `MPC_*` and lock/HUBP/DWB fields: MPC clock/reset, CRC, bypass background color, host read, DPP pending status, miscellaneous pending status, four sets of update-lock bits, HUBP0-3 3DLUT FL config and bias/scale, and DWB0 mux/status.
- `MPCC_OGAM0_*`: the beginning of MPCC output-gamma block 0: OGAM mode/select/current state, LUT index/data/control, and RAM A start controls plus the beginning of start-slope/start-base controls.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated declaration order:

1. Finish DPP2 CM gamma correction definitions from the previous chunk.
2. Emit DPP2 top-level register field definitions.
3. Enter DPP3 address blocks in display-pipe order: converter, cursor CM, scaler, color management, DPP top.
4. Enter MPC address blocks in compositor order: MPCC0, MPCC1, MPCC2, MPCC3, then shared MPC configuration/status.
5. Start MPCC OGAM0 definitions, which continue beyond this chunk.

The generated order matters mainly for human diffing and for consistency with companion offset/address headers. C preprocessing does not impose behavior from declaration order unless consumers rely on `#ifdef` visibility after inclusion, which is not apparent in this slice.

## State and Data Semantics

This header has no C storage state, but the macros describe hardware state fields:

- Shift values are bit offsets within 32-bit MMIO registers, commonly `0x0`, `0x4`, `0x8`, `0xc`, `0x10`, `0x14`, `0x18`, `0x1c`, or `0x1f`.
- Mask values describe the writable/readable field width. Many are packed two-field registers, such as low 16-bit coefficient fields plus high 16-bit coefficient fields (`0x0000FFFFL` and `0xFFFF0000L`), 14-bit coordinate/size fields (`0x00003FFFL` and `0x3FFF0000L`), 18-bit gamma-base/slope fields (`0x0003FFFFL`), or 9-bit LUT offsets (`0x000001FFL`, `0x01FF0000L`).
- Gamma correction RAM A/RAM B region macros encode pairs of regions per register. For each pair, the first region uses low bits for LUT offset and number of segments, and the second region uses the upper half of the word with segment count at bits 28-30.
- LUT access fields such as `*_LUT_INDEX`, `*_LUT_DATA`, and `*_LUT_CONTROL` represent indexed hardware table programming state. The masks imply 9-bit indices and 18-bit data for gamma/OGAM LUTs in this slice.
- Pending, current, status, and update-lock fields represent latched hardware state, for example `*_UPDATE_PENDING`, `*_MODE_CURRENT`, `MPC_DPP_PENDING_STATUS__IN_DPP*_...`, and `MPCC*_MPCC_STATUS__MPCC_IDLE/BUSY/DISABLED`.
- Memory power fields encode force/disable/mode/state bits for CM, DSCL, OBUF, MPCC OGAM, and ISHARP delta LUT memories. These are hardware power-management controls/status values, not software-owned variables.

## Dependencies and Integration Points

This chunk depends on the rest of the generated ASIC register set:

- Companion offset/address macros in the same generated DCN 4.1.0 register family identify the MMIO register addresses; this file only defines field layout.
- Register-access helper code in the AMDGPU DC driver consumes these macros to construct read-modify-write operations. The field naming convention is the dependency contract.
- Adjacent chunks in this same header define earlier DPP2 CM fields and later MPCC OGAM0 fields, plus additional blocks not visible here.
- The hardware documentation or generator input is the real source of truth for bit positions; this file is generated output and has no local validation logic.
- Consumers must include this header in a context where macro names do not collide with other ASIC generations. The long prefixes (`CM3_`, `DSCL3_`, `MPCC0_`, etc.) are the namespacing mechanism.

## Risks and Edge Cases

- Boundary incompleteness: line 15153 starts after the `CM2_CM_GAMCOR_RAMA_REGION_18_19` comment and after earlier RAM A region definitions. Line 17713 ends before the rest of `MPCC_OGAM0_MPCC_OGAM_RAMA_START_BASE_CNTL_*`, end controls, offsets, and region pairs. A per-file report must merge neighboring chunks for complete families.
- Generated-header drift: these macros must match companion register address headers and the ASIC specification. A single wrong shift or mask can cause silent MMIO corruption because there is no type checking around raw macro use.
- Repeated block copy risk: `MPCC0`-`MPCC3` definitions are near-identical. Generator or manual patch mistakes could affect only one instance while review assumes symmetry.
- Packed-field width risk: many registers pack signed/fixed-point or coefficient fields into 16-bit, 18-bit, 19-bit, 27-bit, or 32-bit masks. Callers must clamp and encode values correctly before shifting; the masks do not document signedness, scale, or valid enumerants.
- Read-only versus writable ambiguity: status/current/pending fields are represented the same way as writable controls. The macro names reveal likely semantics, but the header does not enforce access direction.
- Cross-generation collision risk: similar block names exist in other `dcn_*_sh_mask.h` headers. Including the wrong ASIC generation would still compile in many call sites but program incompatible hardware fields.
- Literal suffix portability: masks use `L` suffixes. On Linux-supported builds this is normal, but consumers should still treat them as register-width constants and avoid assumptions about signed `long` arithmetic when composing high-bit masks such as `0xFFFF0000L` or `0xFFFFFFFFL`.

## Unresolved Cross-Chunk References

- The chunk begins inside the DPP2 CM gamma RAM A region table. Earlier chunks define `CM2_CM_GAMCOR_RAMA_*` controls, LUT access, RAM A start/end/offset, and region pairs before 18-19.
- The `DPP_TOP2` address block is visible, but earlier DPP2 converter, cursor, scaler, and CM setup likely appear before this range.
- The MPCC OGAM0 block continues after line 17713. This chunk only reaches the first start-slope/start-base controls and does not cover OGAM0 RAM A end/offset/region definitions, RAM B, HDR/memory controls, or any OGAM1+ blocks if present.
- The register address macros, field enumerant meanings, valid value ranges, and write sequencing are outside this `_sh_mask.h` slice and must be resolved from companion headers, generated register lists, and DCN driver implementation files.
