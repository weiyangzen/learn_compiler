# Chunk Research: chunk_3220df924556_0020

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_sh_mask.h`
Line range: 46783-49309

## Scope

This chunk is a generated AMD DCN 3.0.2 register shift/mask header slice. It contains C preprocessor constants only: each visible `#define` gives either a hardware register-field bit offset through a `__SHIFT` macro or a bit coverage through a `_MASK` macro. There are no functions, structs, enums, inline helpers, storage declarations, or executable statements in this range.

The range starts inside the `DWB_OGAM_RAMA_REGION_10_11` register group, after the first two shift macros for region 10 appear on the previous lines. It then completes the DWB OGAM RAMA region-pair tail, defines the DWB OGAM RAMB start/end/offset/region fields, covers MPC MPCC instances 0 through 4, covers full MPCC OGAM instances 0 through 2, and starts MPCC OGAM instance 3. The range ends inside `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17`, before the final `REGION17_NUM_SEGMENTS_MASK` macro on line 49310.

## APIs And Data Defined

- Defines 2,089 visible register-field macros for compile-time use by AMD display register access code.
- Uses the generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, with register comments such as `//MPCC0_MPCC_CONTROL` and address-block comments such as `// addressBlock: dce_dc_mpc_mpcc0_dispdec`.
- Completes most of the visible `DWB_OGAM_RAMA` region metadata for region pairs `10_11` through `32_33`. The first visible group is partial because `REGION10_LUT_OFFSET__SHIFT` and `REGION10_NUM_SEGMENTS__SHIFT` are just before this range.
- Defines `DWB_OGAM_RAMB` output gamma RAM B fields: per-channel start control, start base, start slope, end base, end value/slope, offsets, and paired exponential-region LUT metadata for region pairs `0_1` through `32_33`.
- Defines repeated MPC blend/composition field sets for MPCC instances 0 through 4: top/bottom source select, OPP ID, blend control, stereo mode control, update-lock selection/status, top and bottom gains, background RGB/YCbCr channels, OGAM memory power control, and MPCC idle/busy/disabled status.
- Defines complete MPCC OGAM field sets for instances 0, 1, and 2. Each instance includes OGAM mode/select/current-state control, LUT index/data/control, RAM A and RAM B per-channel start/end/offset fields, region-pair metadata for `RAMA_REGION_0_1` through `RAMA_REGION_32_33` and `RAMB_REGION_0_1` through `RAMB_REGION_32_33`, gamut-remap coefficient format and mode, and packed A/B matrix coefficient registers.
- Defines the start of MPCC OGAM instance 3 through most of `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17`. The RAMA region-pair sequence continues after this range.

## Control Flow

There is no direct control flow in this chunk. The constants become part of the compile-time register-field API for DCN 3.0.2.

The implied runtime flow is external to this header:

1. DCN 3.0.2 display resource code includes this header together with the matching offset header.
2. Register helper macros combine a register address/offset with these generated shift and mask constants.
3. Higher-level AMD display code programs DWB output gamma, MPCC composition/blending, MPCC output gamma LUTs, and gamut-remap matrices by composing field values with the visible masks and shifts.
4. Status and current-state read paths use the same constants to decode hardware state such as MPCC idle/busy/disabled flags, update-lock status, OGAM current mode/select, and OGAM memory-power state.

## State And Data Effects

- This chunk declares no software state and performs no mutation by itself.
- The constants indirectly control MMIO state when used by register accessors. Correct callers must shift field values by the `__SHIFT` constant and constrain them to the paired `_MASK`.
- The DWB OGAM RAMA/RAMB region macros describe packed LUT-region programming state. Region pairs use a repeated layout: first region LUT offset at bit 0, first region segment count at bit 12, second region LUT offset at bit 16, and second region segment count at bit 28.
- DWB and MPCC OGAM start/end/offset fields represent per-channel B/G/R piecewise-linear curve state. Start controls include both a region start value and a start segment field; end controls split base and end/slope values across separate registers.
- MPCC control fields represent compositor state: input selection, blend mode, alpha multiplication, overlap-only blending, background bits-per-component, bottom-gain mode, global alpha, and global gain.
- MPCC stereo-mode and update-lock fields expose control/status pairs. Some fields configure behavior, while others report current polarity, lock state, idle, busy, or disabled status.
- MPCC OGAM LUT fields expose host access state: LUT index, LUT data, write-color mask, read color selection, debug read, host selection, and configuration mode.
- Gamut-remap fields are packed 16-bit coefficient pairs for two coefficient banks, A and B, plus mode and coefficient-format controls.

## Dependencies

- Depends on the companion DCN 3.0.2 register offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_2_offset.h`; this chunk gives field positions, not MMIO addresses.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn302/dcn302_resource.c` includes this header as the DCN 3.0.2 field-definition source.
- Depends on AMD display register helper macros that expect exactly these generated shift/mask macro names. Renaming a macro can break macro expansion even if the numeric value is unchanged.
- Depends on the hardware register database that generated the values. This header does not encode reset values, legal enum meanings, access permissions, write-one-to-clear behavior, timing constraints, or programming sequences.
- Depends on consumers handling 32-bit register packing correctly. Common masks in this chunk include low 9-bit LUT offsets, 3-bit segment counts, 18-bit curve values, 19-bit offsets/gains, 12-bit background channels, 16-bit matrix coefficients, and high-bit masks such as `0xFF000000L`, `0xFFFF0000L`, and `0x70000000L`.

## Risks And Invariants

- Manual edits are high risk because these constants are hardware ABI data. A typo can compile cleanly while programming or decoding the wrong hardware bits.
- Complete fields should normally have both a `__SHIFT` macro and a `_MASK` macro. This requested range has boundary exceptions at the start and end because it cuts through logical register groups.
- Repeated instance blocks must remain structurally synchronized unless the hardware specification intentionally diverges them. MPCC0 through MPCC4 are highly parallel, and MPCC_OGAM0 through MPCC_OGAM2 repeat the same OGAM/RAMA/RAMB/gamut-remap layout.
- LUT region tables are order-sensitive and width-sensitive. Wrong offsets or segment-count masks can corrupt output gamma curves or make programmed curves address the wrong LUT entries.
- Memory-power control fields are behaviorally sensitive. Incorrect masks or shifts for force, disable, low-power mode, or power-state fields can leave OGAM memories unexpectedly disabled or misreport power state.
- Blend, alpha, gain, and background fields affect final composited pixels. Misaligned masks can cause visible color/alpha errors without an obvious software failure.
- Gamut-remap matrix coefficients are packed in 16-bit halves. Swapping high/low coefficient masks or using the wrong A/B bank can produce incorrect color conversion.
- The `L` suffixes make these C long constants. Consumers should avoid sign-extension or width assumptions when composing values, particularly for masks using the top half or top byte of a 32-bit register.

## Unresolved Cross-Chunk References

- Lines before 46783 contain the beginning of `DWB_OGAM_RAMA_REGION_10_11`; this chunk only sees the second-region shifts and both region masks for that register.
- Earlier chunks contain the start of the DWB OGAM block, including RAM A setup fields and lower region-pair definitions needed to reconstruct the full DWB OGAM programming surface.
- Line 49310 contains the missing `MPCC_OGAM3_MPCC_OGAM_RAMA_REGION_16_17__MPCC_OGAM_RAMA_EXP_REGION17_NUM_SEGMENTS_MASK` macro, and later lines contain the rest of MPCC_OGAM3 RAMA/RAMB and gamut-remap definitions.
- Any MPCC instances beyond 4, if present for this ASIC generation, are outside this range and cannot be inferred from this chunk alone.
- Companion offset headers and any generated register-address macros are outside the chunk, so this report cannot map the visible field definitions to MMIO addresses.
- Driver call sites that apply these macros are outside this header range. Exact sequencing for DWB OGAM LUT upload, MPCC blend programming, OGAM memory power transitions, update locking, and gamut-remap bank switching remains cross-file context.
- Legal value meanings for mode fields such as `MPCC_MODE`, `MPCC_ALPHA_BLND_MODE`, `MPCC_BG_BPC`, `MPCC_OGAM_MODE`, `MPCC_OGAM_SELECT`, LUT color selection, memory power state, and gamut-remap mode are not defined in this chunk and must be resolved from hardware documentation or higher-level AMD display enum mappings.
