# Chunk Research: chunk_5d080f9b58d1_0008

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`
Line range: 17714-20202

## Scope

This chunk is a middle slice of the generated DCN 4.1.0 shift/mask header. It contains C preprocessor definitions for MMIO register bitfields in MPC MPCC output-gamma and MCM shaper blocks.

The range is declarative only. It has no functions, structs, enums, inline helpers, or executable statements. The visible definitions cover the tail of `MPCC_OGAM0`, complete-looking `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` output-gamma bitfield groups, and the beginning of `MPCC_MCM0` MCM shaper bitfields. The chunk starts in the middle of the `MPCC_OGAM0_MPCC_OGAM_RAMA_*` block and ends in the middle of `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31`.

## APIs And Data Defined

- The exposed API is a set of `#define` constants named as `<register>__<field>__SHIFT` and `<register>__<field>_MASK`.
- Consumers use these constants with matching register-offset macros from `dcn_4_1_0_offset.h` and register update helpers that shift, mask, and merge bitfield values.
- The output-gamma blocks define:
  - `MPCC_OGAM*_MPCC_OGAM_CONTROL` fields for `MPCC_OGAM_MODE`, `MPCC_OGAM_SELECT`, `MPCC_OGAM_PWL_DISABLE`, and current-state mirror fields.
  - `MPCC_OGAM*_MPCC_OGAM_LUT_INDEX`, `MPCC_OGAM_LUT_DATA`, and `MPCC_OGAM_LUT_CONTROL` fields for indexed LUT access, color-channel write masks, read color selection, debug read, host selection, and config mode.
  - `MPCC_OGAM*_MPCC_OGAM_RAMA_*` and `RAMB_*` fields for B/G/R start, start segment, start slope, start base, end base, end, end slope, per-channel offsets, and region descriptors.
  - region descriptor registers from `REGION_0_1` through `REGION_32_33`, where each packed register carries two regions. Each region has `LUT_OFFSET` and `NUM_SEGMENTS` fields using repeated shifts `0x0`, `0xc`, `0x10`, and `0x1c` with masks `0x000001FFL`, `0x00007000L`, `0x01FF0000L`, and `0x70000000L`.
  - gamut remap configuration through `MPCC_GAMUT_REMAP_COEF_FORMAT`, `MPCC_GAMUT_REMAP_MODE`, and packed coefficient pairs `MPC_GAMUT_REMAP_C11_C12`, `C13_C14`, `C21_C22`, `C23_C24`, `C31_C32`, and `C33_C34` for matrix banks `A` and `B`.
- The MCM shaper block defines:
  - `MPCC_MCM0_MPCC_MCM_SHAPER_CONTROL` fields for LUT mode and current mode.
  - per-channel shaper offset fields for R/G/B, scale fields for R and packed G/B, LUT index/data fields, and a write-enable/write-select register.
  - `MPCC_MCM0_MPCC_MCM_SHAPER_RAMA_*` start, end, and region descriptor fields.
  - `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_*` start, end, and region descriptors through the first mask line of `RAMB_REGION_30_31`.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is through macro expansion:

1. DCN display code includes this generated shift/mask header along with the matching generated offset header.
2. Register table macros bind a logical register name to its offset, shift, and mask constants.
3. Read/modify/write helpers use `__SHIFT` and `_MASK` definitions to isolate or update one field without disturbing neighboring fields.
4. Hardware-visible behavior changes when consumers write MPCC output gamma LUTs, shaper LUTs, region descriptors, offsets/scales, or gamut remap controls.

The repeated register blocks imply a programming sequence, but that sequence is not implemented here: select/control the LUT path, set LUT index/control, write LUT data, configure RAM A/B regions and start/end parameters, then enable or select the desired gamma/remap mode.

## State And Data Effects

- This header has no local mutable state and performs no reads or writes.
- The constants describe hardware register state owned by the DCN MPC/MPCC display pipeline.
- Output-gamma state represented here includes LUT memory addressing, active/configuration RAM bank selection, B/G/R piecewise-linear region metadata, offsets, start/end bases and slopes, current mode/select mirrors, and optional gamut remap matrix coefficients.
- MCM shaper state represented here includes shaper LUT mode/current mode, RGB offsets and scales, LUT index/data write selection, and RAM A/B region layout.
- Several fields are packed into one 32-bit register. For example, two region descriptors share one register, and gamut remap coefficient pairs use lower and upper 16-bit halves. Consumers must preserve unrelated fields during updates.

## Dependencies

- The matching offset definitions for these register names should be in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_offset.h`.
- Register access depends on AMD display core helper macros and functions that consume generated `__SHIFT` and `_MASK` names, commonly through token pasting in register tables and read/modify/write wrappers.
- The semantic owner is the AMD DCN MPC/MPCC code that programs output gamma, MCM shaper, LUT, and gamut remap hardware. This chunk only supplies field positions and masks.
- The repeated `MPCC_OGAM1`, `MPCC_OGAM2`, and `MPCC_OGAM3` blocks depend on identical field layouts across MPCC OGAM instances. Instance-specific offsets are external.
- Correct use also depends on the hardware programming model for double-buffered RAM A/RAM B LUT configuration and current-state fields, which is outside this generated header.

## Risks And Invariants

- Numeric values are hardware ABI. A wrong shift or mask can silently update the wrong bits in an MMIO register.
- Macro names are part of the API. Token-pasting consumers require exact register and field spellings, including instance numbers, channel suffixes, and `_SHIFT`/`_MASK` suffixes.
- Packed-field invariants must hold: region descriptors consistently use lower LUT offset bits, lower segment-count bits, upper LUT offset bits, and upper segment-count bits; coefficient pairs consistently use `0x0000FFFFL` and `0xFFFF0000L`.
- The visible `MPCC_OGAM0` block is incomplete at the top of this chunk. Any per-instance completeness check must include earlier lines for its control, LUT, and RAMA start B definitions.
- The visible `MPCC_MCM0` block is incomplete at the bottom. A local parser will see `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31` without all four masks in this range.
- Some fields expose current-state mirrors, such as `*_MODE_CURRENT` and `*_SELECT_CURRENT`. Treating those as writable control fields without checking consuming code or hardware docs would be risky.
- RAM A and RAM B definitions are structurally similar but not interchangeable. Copy/paste mistakes between banks or between B/G/R channels would compile if names exist but program the wrong color channel or LUT bank.
- `MPCC_OGAM` and `MPCC_MCM_SHAPER` fields have similar region layouts but different control, LUT data width, and end-base mask widths; broad mechanical substitutions across these blocks can introduce subtle bitfield errors.

## Unresolved Cross-Chunk References

- Lines before 17714 contain the start of the `MPCC_OGAM0` address block, including definitions needed to make the `MPCC_OGAM0` group complete.
- Lines after 20202 contain the remaining masks for `MPCC_MCM0_MPCC_MCM_SHAPER_RAMB_REGION_30_31`, later `RAMB_REGION_32_33` definitions, and likely subsequent MCM/MPCC blocks.
- The corresponding register offsets and base indices are outside this file chunk, so absolute MMIO addresses cannot be resolved here.
- The actual code paths that program OGAM, MCM shaper, LUT, and gamut remap state are outside this generated header.
- The generator input or hardware register database is not visible, so field semantics beyond names, shifts, and masks remain inferred from naming and layout only.
