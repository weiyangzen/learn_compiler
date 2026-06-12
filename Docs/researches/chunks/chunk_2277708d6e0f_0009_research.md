# Chunk Research: chunk_2277708d6e0f_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_1_0_sh_mask.h`
Line range: 19868-22391

## Scope

This chunk is a generated AMD DCN 2.1 register shift/mask header slice. It contains only preprocessor constants, comment-delimited register groups, and addressBlock labels; there are no C functions, structs, declarations, or executable statements in the requested range.

The range starts in the tail of the `CM3_CM_SHAPER_RAMB_REGION_12_13` bitfield group and then covers:

- The end of CM3 shaper RAMB region and CM3 3DLUT/test-debug bitfield definitions.
- `DC_PERFMON14` performance counter and perfmon control/status fields for the DPP3 perfmon address block.
- `MPCC0` through `MPCC7` composition pipe control/status bitfields.
- MPC global configuration, CRC, update pending/taken, update acknowledge, vupdate lock, mux, and denorm clamp fields.
- `MPCC_OGAM0` and `MPCC_OGAM1` output-gamma LUT/register curve fields.
- The beginning of `MPCC_OGAM2`, ending inside its RAMB green end-control group.

## APIs And Data Defined

The visible API surface is a large set of `#define` constants following the generated naming convention:

- `<REGISTER>__<FIELD>__SHIFT` gives the bit offset for a field.
- `<REGISTER>__<FIELD>_MASK` gives the field mask in the 32-bit register image.

These constants are consumed by AMDGPU DC register programming helpers and generated register lists elsewhere. They do not allocate storage and do not create symbols in object files.

Notable groups in this chunk:

- `CM3_CM_SHAPER_RAMB_REGION_14_15` through `CM3_CM_SHAPER_RAMB_REGION_32_33` expose paired shaper RAMB region LUT offsets and segment counts. The first visible lines finish `CM3_CM_SHAPER_RAMB_REGION_12_13`, so this chunk is not aligned to a register-group boundary.
- `CM3_CM_MEM_PWR_CTRL2` and `CM3_CM_MEM_PWR_STATUS2` define shaper/HDR 3DLUT memory power force, disable, and state fields.
- `CM3_CM_3DLUT_*` defines mode, index, 16-bit/30-bit data, RAM selection, write enable, config status, normalization, output offsets/scales, and debug access masks.
- `DC_PERFMON14_*` defines event selection, counted value type, threshold/int controls, per-counter state select/status fields, perfmon run/stop gating, interrupt status/ack, and high/low counter readback fields.
- `MPCC0_MPCC_*` through `MPCC7_MPCC_*` define repeated per-MPCC selection, blending, stereo mode, update-lock, gain, background color, OGAM memory power, stall interrupt, and status fields.
- `MPC_*` defines top-level MPC clock/reset/CRC/perfmon event/bypass background/stall/read/update/lock/mux/denorm fields.
- `MPCC_OGAM0_*`, `MPCC_OGAM1_*`, and the beginning of `MPCC_OGAM2_*` define output-gamma LUT mode/index/data/RAM-control fields plus RAMA/RAMB curve start, slope, end, and region descriptors for RGB channels.

## Control Flow

There is no direct control flow in this chunk. Runtime control flow appears only in the code that includes this header and uses these constants for register read/modify/write operations.

The implied register-programming flow for consumers is:

1. Include this header, usually together with matching address and register-list headers for DCN 2.1.
2. Choose a register instance such as `MPCC3_MPCC_CONTROL` or `MPCC_OGAM1_MPCC_OGAM_RAMA_REGION_10_11` from higher-level display code.
3. Shift values by the `__SHIFT` constants and mask with the `_MASK` constants, often through AMDGPU helper macros rather than open-coded bit arithmetic.
4. Write or read the hardware register through MMIO/SR accessor paths.

The repeated MPCC and OGAM blocks imply loopable hardware instances, but no loop is visible here; the repetition is encoded as separate preprocessor names.

## State And Data Effects

The chunk has no local mutable state. Its effects are indirect and compile-time:

- The masks and shifts determine how callers encode and decode DCN display pipeline registers.
- Incorrect CM3 shaper/3DLUT constants can corrupt color-management LUT programming, shaper curve setup, HDR 3DLUT access, or related memory-power state handling.
- Incorrect `DC_PERFMON14` constants can select the wrong perf counter event, threshold, state, interrupt, or readback fields for DPP3 performance monitoring.
- Incorrect `MPCCn` constants can affect composition pipe routing, alpha blending, stereo-mode control, update locking, gains, background color, OGAM memory power, stall interrupts, and idle/busy/disabled status interpretation.
- Incorrect MPC update or lock masks can cause display update sequencing code to wait on, acknowledge, or lock the wrong pipeline component.
- Incorrect MPCC OGAM LUT/curve masks can cause output-gamma RAM writes to target the wrong RAM bank, channel, region, or segment layout.

## Dependencies

This header depends primarily on generated register naming consistency rather than C-level declarations:

- It must stay synchronized with the corresponding DCN 2.1 register address header, typically nearby `dcn_2_1_0_offset.h` or equivalent generated ASIC register offset files.
- It is used with generated register-list/register-field tables and AMDGPU/DC helper macros that expect the `reg__field__SHIFT` and `reg__field_MASK` naming convention.
- The semantic owners are the AMD Display Core DCN color-management, DPP perfmon, MPC/MPCC composition, update-lock, and output-gamma programming paths outside this chunk.
- The `L` suffix on constants is part of the generated C preprocessor form and should remain compatible with callers that treat these as 32-bit masks.

## Risks And Invariants

- The chunk begins and ends in the middle of logical groups. Line 19868 is already inside `CM3_CM_SHAPER_RAMB_REGION_12_13`, and line 22391 stops before the complete `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` group and before later MPCC_OGAM2 RAMB groups.
- Register names, field names, shift values, and masks are positional hardware contracts. Manual edits are high risk unless regenerated from the ASIC register source.
- Repeated MPCC blocks (`MPCC0` through `MPCC7`) should remain structurally identical except for instance numbers. A drift in one instance can create a hard-to-debug hardware programming mismatch for only one pipe.
- Repeated OGAM blocks (`MPCC_OGAM0`, `MPCC_OGAM1`, partial `MPCC_OGAM2`) should also remain structurally aligned across instances and across RAMA/RAMB channels.
- Field widths are encoded only by masks; no compile-time validation in this chunk proves that masks match shifts or hardware documentation.
- Several field names include suffixes such as `MASK_MASK` for write-enable mask fields. This is expected generated naming, but ad hoc search/replace tooling may mis-handle it.
- Values such as full-register masks (`0xFFFFFFFFL`) and high-bit masks (`0x80000000L`, `0xE0000000L`) should remain unsigned-safe in callers. Changing suffixes or types could introduce sign/width warnings depending on compiler context.

## Unresolved Cross-Chunk References

- The start of `CM3_CM_SHAPER_RAMB_REGION_12_13` is before this chunk, so the full pair of region 12/13 definitions must be reconstructed from the previous chunk.
- The rest of `MPCC_OGAM2_MPCC_OGAM_RAMB_END_CNTL2_G` and later MPCC_OGAM2 RAMB definitions continue after this chunk.
- The matching register address definitions are outside this file slice; this chunk cannot verify that every mask/shift group has a corresponding address macro.
- The generated source or ASIC XML/table that produced these constants is not visible here.
- Runtime consumers in AMDGPU DC color-management, perfmon, MPC, and MPCC code are outside this chunk, so actual access sequencing, locking rules, and register write ordering cannot be validated from this range alone.
