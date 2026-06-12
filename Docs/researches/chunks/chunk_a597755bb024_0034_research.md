# Chunk Research: chunk_a597755bb024_0034

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 81271-84013

## Scope

This chunk is a generated-style register field mask section for AMD NBIO 6.1 ASIC register definitions. It contains C preprocessor macros for `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_*` registers, specifically common digital memory register banks across `CMN2`, `CMN3`, `CMN4`, and the beginning of `CMN5`.

The visible register span is:

- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN2_B0_R8` through `CMN2_B7_R31`, with the chunk starting on the `CMN2_B0_R8__DATA_MASK` line rather than at that register's comment or shift macro.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN3_B0_R0` through `CMN3_B7_R31`.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN4_B0_R0` through `CMN4_B7_R31`.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN5_B0_R0` through `CMN5_B4_R26`, with continuation expected after the chunk.

## APIs And Definitions

The API surface is entirely preprocessor constants. There are no C functions, structs, enums, inline helpers, or executable statements in this range.

Each complete register entry follows the same three-line pattern:

- A comment naming the register, for example `//DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN3_B0_R0`.
- A `__DATA__SHIFT` macro with value `0x0`.
- A `__DATA_MASK` macro with value `0xFFFFL`.

The macros expose a single field named `DATA` per register. Because every visible field has shift `0` and mask `0xFFFFL`, consumers can treat these as 16-bit low-word fields when constructing or extracting values, subject to the corresponding address macros from adjacent register-header files or other sections of this generated header set.

Approximate visible counts from the line range:

- 915 unique register names are visible.
- 914 `__DATA__SHIFT` macros are visible.
- 915 `__DATA_MASK` macros are visible.
- The extra mask relative to shifts is caused by the chunk beginning at `CMN2_B0_R8__DATA_MASK`; its comment and shift are immediately before this chunk.

## Control Flow

There is no runtime control flow in this chunk. The only ordering is generated textual ordering by common-memory group, bank, and row:

- Common-memory group increases from `CMN2` to `CMN5`.
- Within complete groups, bank indices run `B0` through `B7`.
- Within each bank, row/register indices run `R0` through `R31`.

For `CMN2`, the chunk begins after `B0_R8__DATA__SHIFT`, so `CMN2_B0_R8` is only partially visible. For `CMN5`, the chunk ends after `B4_R26`, so the remainder of `CMN5_B4` and later banks are outside this chunk.

## State And Data Model

This chunk defines immutable compile-time constants only. It does not allocate or mutate state.

The logical data model is a regular register map:

- Prefix: `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM`.
- Common memory segment: `CMN2`, `CMN3`, `CMN4`, or `CMN5`.
- Bank: `B0` through `B7` for complete groups in this chunk.
- Register row: `R0` through `R31`.
- Field: `DATA`.
- Field placement: bits 15:0, represented by `__DATA__SHIFT == 0x0` and `__DATA_MASK == 0xFFFFL`.

The chunk does not define register addresses. These macros are field metadata that must be paired with address/register-offset definitions from other generated AMD NBIO register headers or earlier/later sections.

## Dependencies

Direct dependencies are minimal because the file fragment is pure macro data. Practical consumers depend on:

- The matching register address macros for the same `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_*` names, likely in a paired offset/header file for NBIO 6.1.
- Driver register access helpers elsewhere in AMDGPU/DRM code that combine address macros with `*_SHIFT` and `*_MASK` macros.
- Naming consistency with adjacent generated chunks in this same header, since tools and driver code may derive related shift/mask symbols by concatenating register and field names.

No local include directives or external symbols are introduced in this line range.

## Risks

- Boundary incompleteness: the chunk starts on a mask macro for `CMN2_B0_R8`, so analyzing this chunk alone would make that register look missing its comment and shift. The preceding lines show those exist outside the requested range.
- Boundary continuation: the chunk ends at `CMN5_B4_R26`; `CMN5_B4_R27` and following registers continue after the requested range.
- Generated-name fragility: the long macro names encode hardware topology. Any typo in `CMN`, bank, row, `SHIFT`, or `MASK` suffixes would silently break compile-time consumers that use exact macro names.
- Uniform-field assumption: every visible `DATA` mask is `0xFFFFL`. That regularity is useful, but consumers must still use the macros rather than assuming all related registers outside this chunk are identical.
- Type-width assumptions: masks use the `L` suffix. On Linux-supported C targets this is normally fine for these 16-bit masks, but generated mask constants should still be consumed through the driver's established bitfield helpers to avoid ad hoc type handling.

## Unresolved Cross-Chunk References

- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN2_B0_R8__DATA__SHIFT` and its register comment are before line 81271. This chunk contains only its `__DATA_MASK`.
- `DWC_E12MP_PHY_X4_NS_X4_1_RAWCMNX_DIG_MEM_CMN5_B4_R27` through at least the rest of `CMN5_B4` continue after line 84013.
- Register address definitions for the same logical register names are not visible here and must be resolved in sibling generated headers or other chunks.
- Any semantic meaning of the raw common-memory rows (`R0` through `R31`) is not documented in this chunk; it only exposes low-level field positions.
