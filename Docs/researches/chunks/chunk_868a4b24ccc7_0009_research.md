# Chunk Research: chunk_868a4b24ccc7_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_6_0_sh_mask.h`
Line range: 20061-22528

## Scope and Role

This chunk is a generated DCN 3.6.0 register shift/mask header segment. It contains no C functions, types, executable statements, or runtime branches. Its API surface is 2,078 preprocessor constants: 1,039 `__SHIFT` definitions and 1,039 `_MASK` definitions for AMD display MPC/MPCC color pipeline registers.

The requested range starts in the middle of the `MPCC_OGAM2` output-gamma RAMB region macros, covers all visible `MPCC_OGAM3`, covers the complete `dce_dc_mpc_mpcc_mcm0_dispdec` address block, and ends at the first macro of `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33`. The next chunk is required to finish that final register and the rest of the `MPCC_MCM1` block.

## APIs and Macro Families

The macro API convention is:

- `<REGISTER>__<FIELD>__SHIFT`: bit position for a register field.
- `<REGISTER>__<FIELD>_MASK`: already-positioned mask for the same field.

Visible macro prefixes and counts:

- `MPCC_OGAM2`: 77 definitions, finishing RAMB regions 28-33 and gamut remap format/mode/coefficient fields.
- `MPCC_OGAM3`: 444 definitions, a full output-gamma instance for MPCC OGAM3.
- `MPCC_MCM0`: 794 definitions, a complete MPCC MCM0 block.
- `MPCC_MCM1`: 763 definitions, most of MPCC MCM1 through the start of 1D LUT RAMB region 32-33.

Major register families in this chunk:

- `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_*`: tail of output gamma RAMB piecewise-linear region descriptors. Each register packs two regions with `LUT_OFFSET` at shifts 0/16 and `NUM_SEGMENTS` at shifts 12/28, using masks such as `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
- `MPCC_OGAM2_MPC_GAMUT_REMAP_*`: two coefficient banks, A and B, for gamut remap matrix coefficients `C11` through `C34`. Each register carries two 16-bit coefficients.
- `MPCC_OGAM3_MPCC_OGAM_*`: output gamma control, LUT host/index/data/control registers, RAMA/RAMB start/end/slope/base/offset registers, RAMA/RAMB region descriptors for regions 0-33, and gamut remap controls/coefficient banks.
- `MPCC_MCM0_MPCC_MCM_SHAPER_*` and `MPCC_MCM1_MPCC_MCM_SHAPER_*`: shaper LUT controls, channel offsets/scales, 8-bit LUT index, 24-bit LUT data, write enables, RAMA/RAMB start/end controls, and region descriptors for regions 0-33.
- `MPCC_MCM0/1_MPCC_MCM_3DLUT_*`: 3D LUT mode, index, 16-bit-pair data, 30-bit data, read/write control, output normalization factor, and per-channel output offset/scale fields.
- `MPCC_MCM0/1_MPCC_MCM_1DLUT_*`: 1D LUT control, LUT index/data/control, RAMA/RAMB start/end/slope/base/offset registers, and region descriptors.
- `MPCC_MCM0_MPCC_MCM_MEM_PWR_CTRL`: memory power force/disable/low-power/state fields for shaper, 3DLUT, and 1DLUT memories. The equivalent `MPCC_MCM1` memory power control is outside this chunk.

## Control Flow

There is no executable control flow in the chunk. The only practical "flow" is compile-time macro expansion by consumers that include this header and request masks/shifts for a named register field.

The direct DCN36 consumer pattern is visible in `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c`: it includes `dcn_3_6_0_offset.h` and this mask header, then expands `DMUB_DCN35_REGS()` and `DMUB_DCN35_FIELDS()` to populate offset, mask, and shift tables. IRQ and resource code also include this header with the matching offset header.

## State and Data Semantics

This chunk has no mutable software state. It describes hardware state layouts for MPCC color-management blocks:

- OGAM state: output gamma mode/select/PWL-disable fields, current mode/select readback fields, LUT index/data path, RAMA/RAMB PWL regions, per-channel start/end slope/base/offset fields, and gamut remap matrix format/mode/coefficient banks.
- MCM shaper state: shaper LUT mode/current mode, offsets/scales for RGB, LUT index/data/write-selection fields, and RAMA/RAMB region segmentation.
- MCM 3D LUT state: 3DLUT mode/current mode, size, index, RAM selection, write-enable masks, 30-bit enable/data format, read select, normalization factor, and output offset/scale fields.
- MCM 1D LUT state: 1DLUT mode/select/PWL-disable/current fields, LUT host/read/write controls, and RAMA/RAMB PWL region layout matching the OGAM-style LUT region encoding.
- MCM memory power state: only complete for MCM0 in this chunk, with 2-bit force and state fields plus disable/low-power mode bits for shaper, 3DLUT, and 1DLUT memories.

The masks are already shifted into register position and carry `L` suffixes. Consumers must use the matching helper convention; treating masks as unshifted field widths would produce wrong MMIO values.

## Dependencies and Integration Points

The direct dependency is the C preprocessor. This file is not sufficient for register access by itself; it must be paired with DCN36 register offsets, base indices, and register access helpers.

Known integration points in this repository:

- `sources/linux/drivers/gpu/drm/amd/display/dmub/src/dmub_dcn36.c` includes `dcn_3_6_0_offset.h` and this mask header to initialize DMUB DCN36 register tables.
- `sources/linux/drivers/gpu/drm/amd/display/dc/irq/dcn36/irq_service_dcn36.c` includes the same pair for DCN36 IRQ register handling.
- `sources/linux/drivers/gpu/drm/amd/display/dc/resource/dcn36/dcn36_resource.c` includes the same pair for DCN36 resource construction and register definitions.
- `sources/linux/drivers/gpu/drm/amd/include/soc21_enum.h` provides related MPCC MCM enum values, including 3DLUT size/mode/RAM selection, gamma LUT mode/select, LUT configuration, segment count, color read select, and memory power state values.

## Risks

- This is generated hardware-description data. Manual edits can silently corrupt MMIO field programming; a one-bit shift or mask error may affect unrelated hardware fields.
- The chunk begins and ends on partial register families. `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29` is missing its first `LUT_OFFSET__SHIFT` line from this chunk, and `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33` has only its first shift line here.
- Repeated RAMA/RAMB region descriptors are visually repetitive. Generation drift or copy/paste mistakes are hard to spot without scripted comparison against offsets/specs.
- `MPCC_MCM0` and `MPCC_MCM1` are near duplicates but not both complete in this chunk, so local comparison alone cannot validate all instance symmetry.
- Field names such as `*_CURRENT`, `*_MEM_PWR_STATE`, and LUT host/read/write controls imply readback or side-effect-sensitive hardware behavior, but access rules are not encoded in this header.
- The macros are globally named preprocessor symbols. Including conflicting ASIC generation mask headers in the same translation unit can create collisions or wrong field bindings.

## Unresolved Cross-Chunk References

- Previous chunk lines are needed for the start of `MPCC_OGAM2_MPCC_OGAM_RAMB_REGION_28_29` and earlier OGAM2 RAMB/RAMA definitions.
- Next chunk lines are needed for the rest of `MPCC_MCM1_MPCC_MCM_1DLUT_RAMB_REGION_32_33`, the `MPCC_MCM1_MPCC_MCM_MEM_PWR_CTRL` register, and likely subsequent MCM instances.
- Whole-file research should validate this chunk against `dcn_3_6_0_offset.h` to ensure every register family has matching offset/base-index macros.
- Higher-level DCN36 color-management code is needed to determine which of these OGAM/MCM fields are actively programmed versus simply exposed by the generated header.
