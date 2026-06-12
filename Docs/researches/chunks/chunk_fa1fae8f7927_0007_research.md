# Chunk Research: chunk_fa1fae8f7927_0007

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 14612-17192

## Scope

This chunk is a generated AMD GC 9.2.1 register field mask header segment. It contains only preprocessor constants, with no executable functions, types, storage definitions, or include directives. The public surface is the set of `#define` macros mapping hardware register fields to bit shifts and masks.

The chunk contains 2140 `#define` lines. Each register field normally appears as a pair:

- `<REGISTER>__<FIELD>__SHIFT`: bit offset for the field.
- `<REGISTER>__<FIELD>_MASK`: bit mask for the field.

## APIs And Exports

The exported API is macro-only and intended for C code that programs AMD GPU registers. Consumers can combine masks and shifts with register read/modify/write helpers elsewhere in the driver.

Major register families visible in this slice:

- TCP tail definitions: `TCP_GATCL1_DSM_CNTL`, `TCP_CNTL2`, `TCP_UTCL1_CNTL1`, `TCP_UTCL1_CNTL2`, `TCP_UTCL1_STATUS`, `TCP_PERFCOUNTER_FILTER`, and `TCP_PERFCOUNTER_FILTER_EN`.
- `gc_gdspdec` GDS definitions: per-VMID GDS base/size, GWS VMID ranges, OA VMID ranges, GWS reset registers, OA reset registers, GDS enhance controls, CGPG restore, and context-switch counters for CS/GFX/VS/PS/GS paths.
- `gc_rasdec` RAS signature definitions: control, mask, and unit signatures for SX, DB, PA, VGT, SQ, SC, IA, SPI, TA, TD, CB, and BCI.
- `gc_gfxdec0` graphics state definitions: DB render/depth/stencil controls, HTILE and depth/stencil base addresses, PA scissor/window/viewport registers, CB target/shader/blend/DCC controls, CP context identifiers, TA base address fields, VGT primitive restart index, PA clip viewport scale/offset registers, user clip plane registers, and SPI pixel-shader input controls.

Repeated indexed macro groups define homogeneous register arrays:

- `GDS_VMID0_BASE` through `GDS_VMID15_SIZE`.
- `GDS_GWS_VMID0` through `GDS_GWS_VMID15`.
- `GDS_OA_VMID0` through `GDS_OA_VMID15`.
- `GDS_*_CTXSW_CNT0` through `CNT3` for multiple shader/compute stages.
- `PA_SC_VPORT_SCISSOR_0_*` through `PA_SC_VPORT_SCISSOR_15_*`.
- `PA_SC_VPORT_ZMIN_0` through `PA_SC_VPORT_ZMAX_15`.
- `PA_CL_VPORT_{XSCALE,XOFFSET,YSCALE,YOFFSET,ZSCALE,ZOFFSET}` for viewport 0 through 15.
- `PA_CL_UCP_0_*` through `PA_CL_UCP_5_*`.
- `SPI_PS_INPUT_CNTL_0` through the partial `SPI_PS_INPUT_CNTL_19` group.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is declarative:

1. A short TCP register tail continues from the previous chunk.
2. The `gc_gdspdec` address block defines GDS VMID allocation, resource reset, reset masks, and context-switch counter field macros.
3. The `gc_rasdec` block defines RAS signature register field macros.
4. The `gc_gfxdec0` block defines graphics pipeline state fields for DB, PA, CB, CP, TA, VGT, and SPI.

The ordering matters only for human/generated organization and for merge reviewers; preprocessor consumers can reference any macro after including the whole header.

## State And Data Model

The state modeled by this chunk is hardware register state, not C process state.

- TCP fields model cache, UTCL1/GPUVM response, invalidation, snoop, fragment, status, and performance-counter filter controls.
- GDS fields model per-VMID memory windows, global wave sync and ordered-append resources, reset controls, compute wave ID limits, clock/power enhancement bits, context-switch counters, and restore metadata.
- RAS fields expose signature capture/masking fields used for reliability/error analysis across graphics units.
- DB fields model depth, stencil, HTILE, render overrides, clear values, compression/decompression behavior, and depth/stencil memory base addresses.
- PA/SC/CL fields model screen/window/clip/viewport scissors, edge rules, raster configuration, viewport depth ranges, viewport transforms, and user clip plane coefficients.
- CB fields model color target write masks, shader export masks, blend constants, and DCC compression policy controls.
- SPI pixel shader input fields model attribute offset/default/flat-shade/cylindrical-wrap/point-sprite/duplication/FP16 interpolation and validity bits.

Many macros use full-width masks such as `0xFFFFFFFFL` for payload registers that are interpreted as fixed-point, floating-point, address, or index values by hardware rather than by this header.

## Dependencies

This chunk has no direct C include dependencies. Its correctness depends on alignment with:

- The companion register offset header for GC 9.2.1, which supplies register addresses with matching names.
- Driver helper macros/functions that apply `*_MASK` and `*__SHIFT` fields when composing register values.
- ASIC register specifications used to generate this file.
- Adjacent chunks of the same header, because this chunk begins and ends inside larger register-definition sequences.

The macro naming convention is the primary dependency contract. Code elsewhere expects exact names, including indexed suffixes and double-underscore field separators.

## Risks

- Manual edits are high risk. A wrong mask or shift can silently program the wrong hardware bit and cause GPU hangs, invalid memory behavior, rendering corruption, or broken power/performance tuning.
- Boundary splits are risky for generated headers. This chunk starts in the middle of `TCP_GATCL1_DSM_CNTL` and ends in the middle of `SPI_PS_INPUT_CNTL_19`; merged research must not treat this chunk as a complete semantic file section.
- Repeated indexed groups are easy to corrupt mechanically. Off-by-one suffixes in VMID, viewport, context-switch counter, or SPI input-control groups would compile cleanly but target the wrong register field.
- Many fields are reserved, spare, or unused masks. Consumers must preserve reserved-bit behavior according to the hardware spec and should avoid assuming writable semantics from the existence of a mask macro.
- Hex literals use an `L` suffix and are intended as unsigned bit patterns in register programming contexts. Call sites must avoid sign-extension or width assumptions when composing 32-bit values.

## Unresolved Cross-Chunk References

- Lines 14612-14616 are only the tail of `TCP_GATCL1_DSM_CNTL`; the first shift macro for `SEL_DSM_TCP_GATCL1_IRRITATOR_DATA_A0` and the register comment appear in the previous chunk.
- `SPI_PS_INPUT_CNTL_19` is incomplete at the end of this chunk. Only `OFFSET`, `DEFAULT_VAL`, and `FLAT_SHADE` shifts are visible by line 17192; the remaining shifts and masks must be in the next chunk.
- Earlier chunks likely contain the start of the TCP address block and other TCP registers needed to understand the full TCP macro family.
- Later chunks likely continue the SPI pixel-shader input-control sequence and subsequent `gc_gfxdec0` register definitions.
- This chunk exposes masks only; corresponding register address macros and any semantic helper functions are outside this file or outside this line range.
