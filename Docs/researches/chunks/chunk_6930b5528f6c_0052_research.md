# Chunk Research: chunk_6930b5528f6c_0052

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`
Line range: 126193-128935

## Scope

This chunk is a generated AMD NBIO 6.1 register bitfield header section for `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_*` registers. It contains preprocessor macros only: no functions, structs, enums, executable statements, or include directives are introduced inside the range.

The visible register family spans:

- Boundary tail of `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28`: only `DATA_MASK` is in this chunk; the matching comment and `DATA__SHIFT` are immediately before the range.
- Complete register entries from `CMN2_B3_R29` through `CMN6_B0_R14`.
- Full banks covered inside the chunk include `CMN2_B4` through `CMN2_B7`, all `CMN3_B0` through `CMN5_B7`, and the start of `CMN6_B0`.

Each complete register entry follows the same generated pattern:

- A comment naming the register, for example `//DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN4_B2_R17`.
- A `__DATA__SHIFT` macro set to `0x0`.
- A `__DATA_MASK` macro set to `0xFFFFL`.

## APIs and Macro Contract

The exported interface is a dense set of C preprocessor constants. For every complete register in this range, consumers can use:

- `<REGISTER>__DATA__SHIFT` to identify the least-significant bit of the `DATA` field.
- `<REGISTER>__DATA_MASK` to isolate or compose the 16-bit `DATA` field.

The field contract is uniform: `DATA` occupies bits 15:0 for every complete entry in this chunk. The `0xFFFFL` suffix makes the mask a long integer constant, matching the style of the surrounding generated AMD register headers.

This file supplies only shift/mask metadata. It is paired with sibling generated headers for the same NBIO generation:

- `nbio_6_1_offset.h` / `nbio_6_1_smn.h` for register addresses or SMN identifiers.
- `nbio_6_1_default.h` for reset/default values.

The AMD driver code includes this header through NBIO and Vega aggregation paths, including `drivers/gpu/drm/amd/amdgpu/nbio_v6_1.c`, `drivers/gpu/drm/amd/amdgpu/mxgpu_ai.c`, `pm/powerplay/hwmgr/vega10_inc.h`, and `pm/powerplay/hwmgr/vega12_inc.h`. No direct in-tree use of the specific `RAWCMNX_DIG_MEM` symbols in this chunk was visible from a targeted search; they appear to be generated register metadata available for low-level access paths or future/manual diagnostics.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header expands constants at compile time only. Any read-modify-write behavior, polling, programming sequence, or hardware side effect is external to this chunk and would occur in code that combines these masks/shifts with register addresses from the offset/SMN headers.

## State and Data Model

The chunk models a contiguous generated register-memory naming grid:

- Common-memory groups: partial `CMN2`, all `CMN3`, all `CMN4`, all visible `CMN5`, and start of `CMN6`.
- Banks: `B0` through `B7` depending on the common-memory group.
- Rows/register indices: mostly `R0` through `R31`; the line range boundaries cut into `CMN2_B3_R28` at the start and stop at `CMN6_B0_R14` at the end.

The state represented by these macros is hardware register bit layout, not software-owned mutable state. Every visible `DATA` field is a 16-bit payload at shift zero, so software state derived from these macros is expected to be masked before writes and shifted after reads by generic register helper code.

## Dependencies

This chunk depends on the surrounding generated register set for complete usefulness:

- The starting `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28__DATA_MASK` line depends on the previous chunk for the corresponding register comment and `__DATA__SHIFT`.
- Register address/default metadata for these names lives outside this file, especially `nbio_6_1_default.h` for `smn..._DEFAULT` values and the NBIO offset/SMN headers for addressability.
- Consumers depend on standard AMDGPU register helper conventions such as `RREG32*`, `WREG32*`, `SOC15_REG_OFFSET`, and manual mask/shift composition, but those helpers are not referenced directly in this macro-only slice.

## Risks

- Because this is generated hardware metadata, accidental manual edits can silently corrupt register programming by changing field width or shift while still compiling cleanly.
- The chunk boundaries split register entries. A per-chunk analysis that treats this range as standalone would miss that `CMN2_B3_R28__DATA_MASK` is only half of an entry and that `CMN6_B0_R15` continues immediately after the range.
- The repeated names are long and differ only by `CMN`, `B`, and `R` indices; copy/paste or generator errors would be hard to detect by normal compiler diagnostics unless a consumer references the missing or incorrect macro.
- The uniform `0xFFFFL` mask suggests 16-bit fields, while underlying register storage and access helpers are generally 32-bit. Callers must preserve unrelated upper bits when doing writes unless hardware semantics say otherwise.

## Unresolved Cross-Chunk References

- Previous chunk: completes the `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN2_B3_R28` entry by providing its comment and `__DATA__SHIFT`.
- Next chunk: continues from `DWC_E12MP_PHY_X4_NS_X4_3_RAWCMNX_DIG_MEM_CMN6_B0_R15` after this range.
- Other file chunks for `nbio_6_1_offset.h`, `nbio_6_1_smn.h`, and `nbio_6_1_default.h` are needed to map these field macros to concrete addresses and reset values.
