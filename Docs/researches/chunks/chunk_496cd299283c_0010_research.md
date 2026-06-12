# Chunk Research: chunk_496cd299283c_0010

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_sh_mask.h`
Line range: 22458-24963

## Scope

This chunk is a contiguous slice of the generated DCN 3.1.6 register shift/mask header. It contains only preprocessor definitions and register-section comments; there are no functions, types, variables, or executable statements in this range.

The first requested line is the final mask macro for `CM3_CM_BLNDGAM_RAMB_REGION_4_5`, so the logical register group starts before this chunk at line 22450. The final requested line is the comment for `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE`; that register's field macros begin immediately after the chunk at line 24964. Those boundaries are important for any merged report or parser.

## APIs And Data Contract

The exported interface is a set of C preprocessor constants named in the generated pattern:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for a field inside a memory-mapped display register.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the same field.

Consumers combine these definitions with matching register-address macros from `dcn_3_1_6_offset.h` and common AMD display register helpers, such as field read/write macros that take a register, field, shift, and mask pair. This header is included by DCN 3.1.6 resource and DMUB code in `dcn316_resource.c` and `dmub_dcn316.c`.

Major register families visible in this chunk:

- `CM3_CM_BLNDGAM_RAMB_REGION_*`: late blend-gamma RAM B region descriptors for regions 4-33. Each pair register packs two regions with LUT offset and segment count fields.
- `CM3_CM_*`: color-management controls for HDR multiplier, memory power, dealpha, coefficient format, shaper LUT programming, shaper RAM A/B region descriptors, 3D LUT programming, test/debug index/data.
- `DPP_TOP3_*`: DPP instance 3 top-level control, soft reset, CRC, and host-read fields.
- `DC_PERFMON14_*` and `DC_PERFMON15_*`: performance counter and perfmon control/status/value fields for DPP and MPC performance monitor blocks.
- `MPCC0_*` through `MPCC3_*`: MPCC selection, blending/composition control, stereo/mode control, update-lock selection, gains, background color, memory power, and status fields.
- `MPC_*`, `ADR_*`, `CFG_*`, `CUR_*`: MPC clock/reset, CRC, pending status, DWB mux, and vupdate-lock set fields.
- `MPCC_OGAM0_*`: full output-gamma block 0 definitions, including control, LUT index/data/control, RAM A/B start/end/offset/region descriptors, and gamut-remap coefficient registers.
- `MPCC_OGAM1_*`: output-gamma block 1 definitions from control through RAM B region 32/33 plus the coefficient-format register; the gamut-remap mode group is only introduced by comment at the chunk end.

## Control Flow

There is no local control flow. At compile time, the C preprocessor substitutes these constants into display-driver register access code. At runtime, the control flow lives in the DCN 3.1.6 display resource, DMUB, MPC/MPCC, DPP, color-management, gamma, and perfmon code that writes or reads the registers.

The implied runtime pattern is:

1. Driver code selects a register address from the corresponding offset header.
2. It uses this header's `__SHIFT` and `_MASK` constants to pack, update, or decode fields in the register value.
3. Hardware state changes occur through memory-mapped register writes, not through any code in this header.

## State And Semantics

The chunk describes hardware register state rather than storing program state.

Important state surfaces:

- Color pipeline state in `CM3_CM_*`: blend gamma, HDR multiplier, dealpha, coefficient formats, shaper LUT/RAM layout, 3D LUT mode/data/read-write control, normalization, and output offsets.
- Memory power state in `CM3_CM_MEM_PWR_*` and `MPCC*_MPCC_MEM_PWR_CTRL`: force/disable controls and state bits for LUT or MPCC memories.
- DPP instance 3 state in `DPP_TOP3_*`: enable, mode, reset, CRC, and host readback fields.
- Performance monitor state in `DC_PERFMON14_*` and `DC_PERFMON15_*`: counter enable/clear/start mode, counter state, selected events, counter windows, and sampled values.
- MPC/MPCC state: composition routing, alpha/blend mode controls, gains, background color, CRC controls/results, pending/update-lock status, and DWB mux selection.
- MPCC output gamma state in `MPCC_OGAM0_*` and `MPCC_OGAM1_*`: LUT selection/index/data, RAM A/B region geometry, start/end points, offsets, and gamut-remap coefficient register layouts.

Most packed fields repeat a stable generated layout. Region pair registers generally use low-half fields for the even region and high-half fields for the odd region: LUT offset at shift `0x0` or `0x10`, segment count at `0xc` or `0x1c`, masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`. Two-value coefficient registers often pack one 16-bit value at shift `0x0` and another at shift `0x10`.

## Dependencies

Visible and nearby dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_6_offset.h`: supplies matching register-address macros. This chunk only supplies field encodings.
- Common AMD display register access macros and generated register lists that concatenate register and field names to find `__SHIFT` and `_MASK` definitions.
- DCN 3.1.6 users including `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn316/dcn316_resource.c` and `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn316.c`, both of which include this header.
- Hardware register documentation or generator input for DCN 3.1.6. The chunk itself does not explain legal values, timing requirements, or field side effects.
- Adjacent chunks of this same generated header for incomplete register groups at both boundaries and for the rest of `MPCC_OGAM1` gamut-remap fields.

## Risks And Edge Cases

- This file is generated-style hardware ABI data. A wrong shift or mask compiles cleanly but can program the wrong hardware bits.
- The chunk begins in the middle of `CM3_CM_BLNDGAM_RAMB_REGION_4_5`; line 22458 is only the `REGION5_NUM_SEGMENTS_MASK`. The associated comment, other fields, and masks are before the requested range.
- The chunk ends on the `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE` comment. Its actual shift and mask definitions are outside the range, so this chunk alone cannot describe that register's field layout.
- Repeated RAM region definitions are easy to mechanically misalign. Region numbers in the register name and field name must stay paired, especially for even/odd packed region registers.
- Several controls expose `*_CURRENT`, status, pending, or power-state fields. Read/write direction and hardware latching behavior are not visible from the masks alone.
- Fields using broad masks such as `0xFFFFFFFFL`, high-bit masks, or signed-looking coefficient fields depend on caller-side type handling. The `L` suffix and target word width should be preserved.

## Unresolved Cross-Chunk References

- The start of `CM3_CM_BLNDGAM_RAMB_REGION_4_5` is before line 22458 and is needed for a complete description of that register.
- Earlier chunks contain the rest of the `CM3_CM_BLNDGAM` control, LUT, RAM A, and early RAM B groups that establish the full blend-gamma programming sequence.
- Lines after 24963 contain the shift/mask macros for `MPCC_OGAM1_MPCC_GAMUT_REMAP_MODE` and the remaining `MPCC_OGAM1_MPC_GAMUT_REMAP_*` coefficient fields.
- The paired offset header is required to map these field names to actual register addresses and base indexes.
- Runtime semantics, legal programming order, locking requirements, and side effects are in display driver code and hardware documentation outside this header chunk.
