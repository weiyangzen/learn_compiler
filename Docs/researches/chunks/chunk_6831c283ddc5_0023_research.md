# Chunk Research: chunk_6831c283ddc5_0023

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_5_0_sh_mask.h`
Line range: 48866-51087

## Scope

This chunk is a generated-style register bitfield header fragment for DCN 3.5 MPCC MCM blocks. It contains only C preprocessor `#define` constants for field shifts and masks; it does not define functions, structs, enums, runtime data, or executable control flow. The visible macros describe MPCC color-management register fields for the tail of `MPCC_MCM1`, the full visible `MPCC_MCM2` block, and most of the visible `MPCC_MCM3` block up to an incomplete `1DLUT_RAMB_REGION_26_27` field group.

## APIs and Exports

The exported API surface is a large set of macro constants consumed by AMDGPU/DC display register access helpers. Each macro follows the local naming convention:

- `<block>_<register>__<field>__SHIFT`
- `<block>_<register>__<field>_MASK`

The primary block prefixes in this chunk are:

- `MPCC_MCM1_MPCC_MCM_*`: starts midstream at the final mask for `SHAPER_RAMA_REGION_14_15`, then covers the rest of MPCC MCM1 shaper RAM regions, 3DLUT, 1DLUT, and memory power fields.
- `MPCC_MCM2_MPCC_MCM_*`: covers a complete repeated set for shaper, 3DLUT, 1DLUT, and memory power fields visible in this chunk.
- `MPCC_MCM3_MPCC_MCM_*`: covers shaper, 3DLUT, and 1DLUT fields through the first three shift macros of `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27`.

Visible register families include:

- Shaper LUT control and data: `SHAPER_CONTROL`, `SHAPER_LUT_INDEX`, `SHAPER_LUT_DATA`, `SHAPER_LUT_WRITE_EN_MASK`, per-channel `SHAPER_OFFSET_*`, `SHAPER_SCALE_R`, and `SHAPER_SCALE_G_B`.
- Shaper RAM A/B piecewise-linear region descriptors: `SHAPER_RAMA_*` and `SHAPER_RAMB_*`, including start controls, end controls, and paired region registers `REGION_0_1` through `REGION_32_33` where present.
- 3D LUT programming and output normalization: `3DLUT_MODE`, `3DLUT_INDEX`, `3DLUT_DATA`, `3DLUT_DATA_30BIT`, `3DLUT_READ_WRITE_CONTROL`, `3DLUT_OUT_NORM_FACTOR`, and `3DLUT_OUT_OFFSET_{R,G,B}`.
- 1D LUT programming and RAM A/B regions: `1DLUT_CONTROL`, `1DLUT_LUT_INDEX`, `1DLUT_LUT_DATA`, `1DLUT_LUT_CONTROL`, `1DLUT_RAMA_*`, and `1DLUT_RAMB_*`.
- Memory power control for MCM submemories: `MEM_PWR_CTRL` fields for shaper, 3DLUT, and 1DLUT force/disable/low-power/state bits in `MPCC_MCM1` and `MPCC_MCM2`; the corresponding `MPCC_MCM3` memory power block begins after this chunk.

## Bitfield Layout Patterns

Most paired region registers share a fixed packing pattern:

- Region N `LUT_OFFSET`: shift `0x0`, mask `0x000001FFL`.
- Region N `NUM_SEGMENTS`: shift `0xc`, mask `0x00007000L`.
- Region N+1 `LUT_OFFSET`: shift `0x10`, mask `0x01FF0000L`.
- Region N+1 `NUM_SEGMENTS`: shift `0x1c`, mask `0x70000000L`.

The shaper RAM start controls use a 18-bit start value at shift `0x0` with mask `0x0003FFFFL`, plus a start segment field at shift `0x14` with mask `0x07F00000L`. Shaper RAM end controls pack a 16-bit end field at shift `0x0` with mask `0x0000FFFFL` and a base field at shift `0x10` with mask `0x3FFF0000L`.

The 1DLUT RAM A/B start/end controls differ from shaper end controls: start, start slope, start base, and end base fields use 18-bit masks `0x0003FFFFL`; end value plus end slope registers use lower and upper 16-bit masks `0x0000FFFFL` and `0xFFFF0000L`. 1DLUT per-channel offsets use mask `0x0007FFFFL`.

3DLUT control fields expose mode, size, index, data, 30-bit data lanes, read/write controls, output normalization, and per-channel offset/scale pairs. Output offset registers pack offset in the low 16 bits and scale in the high 16 bits.

`MEM_PWR_CTRL` groups pack force, disable, low-power mode, and state fields for shaper, 3DLUT, and 1DLUT memories across low, middle, and high bit positions. In this chunk the complete `MEM_PWR_CTRL` shift/mask groups are visible for `MPCC_MCM1` and `MPCC_MCM2`.

## Control Flow

There is no runtime control flow in this chunk. All behavior is declarative: other driver code includes this header and uses the constants to compose, mask, read, or update MMIO register fields. The effective control flow exists in external register helper macros and DCN programming code that pair these `*_SHIFT` and `*_MASK` definitions with register addresses from sibling ASIC register headers.

## State Model

The hardware state represented by these definitions is MPCC MCM color pipeline state:

- Shaper LUT state, including LUT mode, index/data write path, write enable masks, per-channel offsets/scales, and RAM A/B piecewise-linear region topology.
- 3DLUT state, including LUT mode/size, index/data transport, read/write status and select bits, output normalization, and RGB output offset/scale.
- 1DLUT state, including mode/select/current state bits, host/index/data controls, RAM A/B region topology, per-channel start/end/slope/base fields, and offsets.
- Memory power state for shaper/3DLUT/1DLUT SRAMs where the full `MEM_PWR_CTRL` group is present.

The macros themselves hold no mutable state. They encode hardware field contracts that must match the register specification exactly.

## Dependencies

This chunk depends on surrounding generated register headers for complete use:

- Register address definitions are not present here and are expected in the corresponding DCN 3.5 register header files.
- Higher-level register access macros in AMDGPU/DC code are expected to consume these shift/mask names by convention.
- The naming and layout repeat across MPCC MCM instances, so code may rely on table-generated structures or macro concatenation patterns elsewhere in the driver.
- Adjacent chunks provide the missing beginning and ending of several logical register groups, especially because this chunk starts and ends inside repeated field sequences.

## Risks

- Boundary truncation risk: line 48866 is only the final `MASK` macro for `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_14_15`; the corresponding shifts and earlier masks are outside this chunk.
- Boundary truncation risk: line 51087 stops after `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27__...REGION27_LUT_OFFSET__SHIFT`; the remaining shift and masks for that same register are in the next chunk.
- Because these constants are generated hardware contracts, a single wrong mask or shift can silently corrupt color-management programming, LUT loading, or memory power control.
- Many repeated region groups differ only by instance number, RAM side, and region index. Manual edits are therefore prone to copy/paste errors that compile cleanly.
- Mask constants use `L` suffixes and packed 32-bit values. Consumers must avoid sign/width assumptions if these are promoted in expressions, though the masks here are conventional for kernel register programming.
- Incomplete logical groups at chunk boundaries should not be evaluated as absent hardware support; the missing macros are visible cross-chunk references, not necessarily missing definitions.

## Unresolved Cross-Chunk References

- The full `MPCC_MCM1_MPCC_MCM_SHAPER_RAMA_REGION_14_15` group begins before line 48866 and should be reconciled with the prior chunk.
- Earlier `MPCC_MCM1` shaper control, scale, RAMA start, offset, and lower RAMA region definitions begin before this chunk.
- The `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_26_27` group continues after line 51087 with at least `REGION27_NUM_SEGMENTS__SHIFT` and four masks.
- The `MPCC_MCM3_MPCC_MCM_1DLUT_RAMB_REGION_28_29`, `30_31`, `32_33`, and `MPCC_MCM3_MPCC_MCM_MEM_PWR_CTRL` definitions follow after this chunk.
- Whole-file consumers need adjacent chunks to verify whether all MPCC MCM instances expose identical macro families and whether any generation differences are intentional.
