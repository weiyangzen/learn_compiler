# Chunk Research: chunk_c6df5009774d_0001

Source: `sources/linux/drivers/staging/media/ipu3/ipu3-tables.c`  
Line range: 1-8066

## Scope

This chunk is the beginning of the Intel IPU3 CSS tables source. It contains file metadata, one local macro, and the first large portion of the exported Bayer downscaler configuration table:

- SPDX and Intel copyright lines.
- `#include "ipu3-tables.h"`, which provides the table declarations, BDS constants, and ABI structure definitions through `ipu3-abi.h`.
- `#define X 0`, a "don't care" placeholder macro. It is defined here but not used inside this line range.
- Start of `const struct imgu_css_bds_config imgu_css_bds_configs[IMGU_BDS_CONFIG_LEN]`.
- Complete BDS table entries for scale factors `32 / (32 + 0)` through `32 / (32 + 85)`.
- Start of the `32 / (32 + 86)` BDS table entry, including the complete horizontal phase arrays and the first nine odd horizontal phase records before the chunk ends.

The chunk has no functions, branches, loops, or runtime code of its own. Its behavior is entirely the immutable data it contributes to the BDS lookup table.

## APIs And Data Surface

The public symbol defined in this chunk is:

- `imgu_css_bds_configs[IMGU_BDS_CONFIG_LEN]`: an exported `const struct imgu_css_bds_config` array declared in `ipu3-tables.h`.

`struct imgu_css_bds_config` is a driver-local convenience wrapper around packed firmware ABI structures:

- `hor_phase_arr`: horizontal BDS filter coefficients as `struct imgu_abi_bds_phase_arr`.
- `ver_phase_arr`: vertical BDS filter coefficients as `struct imgu_abi_bds_phase_arr`.
- `ptrn_arr`: sample/drop pattern as `struct imgu_abi_bds_ptrn_arr`.
- `sample_patrn_length`: pattern length copied into horizontal and vertical BDS control bitfields.
- `hor_ds_en`: horizontal downscale enable flag.
- `ver_ds_en`: vertical downscale enable flag.

The header fixes the table length at `IMGU_BDS_CONFIG_LEN == 97`, with `IMGU_BDS_GRANULARITY == 32` and `IMGU_BDS_MIN_SF_INV == 32`. Runtime code indexes the table with `bds_ds - IMGU_BDS_MIN_SF_INV`, where `bds_ds` is the integer inverse scale factor calculated from the effective and BDS rectangle heights. Therefore entry `n` corresponds to scale factor `32 / (32 + n)`.

## Table Format

Each complete BDS entry in this chunk follows the same initializer shape:

```c
{
	/* Scale factor 32 / (32 + n) = ... */
	.hor_phase_arr = {
		.even = { ... },
		.odd = { ... } },
	.ver_phase_arr = {
		.even = { ... },
		.odd = { ... } },
	.ptrn_arr = { { ... } },
	.sample_patrn_length = ...,
	.hor_ds_en = ...,
	.ver_ds_en = ...
}
```

The phase arrays are arrays of packed `struct imgu_abi_bds_phase_entry` records. Each visible record initializes seven fields:

- `coeff_min2`
- `coeff_min1`
- `coeff_0`
- `nf`
- `coeff_pls1`
- `coeff_pls2`
- `coeff_pls3`

The packed ABI entry also has an eighth `reserved` byte. Because the initializers provide seven values, the reserved byte is zero-filled by C aggregate initialization.

The first table entry, scale factor `1.0`, disables downscaling with `.hor_ds_en = 0` and `.ver_ds_en = 0`, uses one repeated neutral phase record, and has `.sample_patrn_length = 2`. All complete entries after that in this chunk enable both horizontal and vertical downscaling.

Most entries duplicate the horizontal phase arrays into the vertical phase arrays. The copied data lets the later parameter setup code assign horizontal and vertical BDS firmware blocks independently while using the same filter kernel for symmetric scaling factors.

## Control Flow

There is no local control flow in this chunk, but the data participates in runtime parameter setup in `ipu3-css-params.c`.

Runtime flow visible from dependent code:

1. The CSS parameter builder computes `bds_ds` from `css_pipe->rect[IPU3_CSS_RECT_EFFECTIVE].height * IMGU_BDS_GRANULARITY / css_pipe->rect[IPU3_CSS_RECT_BDS].height`.
2. It rejects values below `IMGU_BDS_MIN_SF_INV` or outside `ARRAY_SIZE(imgu_css_bds_configs)`.
3. It selects `cfg_bds = &imgu_css_bds_configs[bds_ds - IMGU_BDS_MIN_SF_INV]`.
4. It copies `cfg_bds->sample_patrn_length` and `cfg_bds->hor_ds_en` into `acc->bds.hor.hor_ctrl0`.
5. It copies `cfg_bds->ptrn_arr` and `cfg_bds->hor_phase_arr` into the horizontal BDS firmware parameter block.
6. It copies the same pattern length, `cfg_bds->ver_ds_en`, `cfg_bds->ptrn_arr`, and `cfg_bds->ver_phase_arr` into the vertical BDS firmware parameter block.
7. It calls per-stripe BDS setup and then sets `acc->bds.enabled = cfg_bds->hor_ds_en || cfg_bds->ver_ds_en`.

The table data therefore controls whether the BDS stage is enabled and provides the exact sample pattern and phase coefficients loaded into the packed ABI parameter buffer.

## State Represented

This chunk represents immutable hardware tuning state for the IPU3 Bayer downscaler:

- Complete scale-factor entries from `32/32` down to `32/117`.
- A partial entry for `32/118`.
- Horizontal and vertical polyphase coefficient tables for even and odd phases.
- Sample/drop patterns encoded as up to eight 32-bit words, matching `IMGU_ABI_BDS_SAMPLE_PATTERN_ARRAY_SIZE`.
- Pattern lengths ranging from very short repeating patterns to long patterns in the 200+ range. The largest complete pattern length visible is `234` for scale factor `32 / (32 + 85)`.
- Enable flags that distinguish the pass-through `1.0` entry from downscaling entries.

Several entries use fewer than the ABI maximum of 32 phase records per even or odd array. Missing phase records are zero-filled by aggregate initialization. Entries with more complex fractional scale factors tend to use many more phase records and longer sample patterns.

## Dependencies

Direct dependencies:

- `ipu3-tables.h` declares `imgu_css_bds_configs`, defines `IMGU_BDS_CONFIG_LEN`, `IMGU_BDS_GRANULARITY`, and `IMGU_BDS_MIN_SF_INV`, and defines `struct imgu_css_bds_config`.
- `ipu3-abi.h`, included by `ipu3-tables.h`, defines the packed BDS ABI structures copied into firmware parameter buffers:
  - `struct imgu_abi_bds_ptrn_arr`
  - `struct imgu_abi_bds_phase_entry`
  - `struct imgu_abi_bds_phase_arr`
  - horizontal and vertical BDS control/parameter structures
- `ipu3-css-params.c` consumes this table when building `acc->bds`.
- CSS rectangle state, especially `IPU3_CSS_RECT_EFFECTIVE` and `IPU3_CSS_RECT_BDS`, determines which table entry is selected at runtime.

The chunk is also coupled to C aggregate initialization semantics: zero-fill of omitted phase entries and reserved fields is part of the represented state.

## Risks And Fragility

- The array length contract is strict. `IMGU_BDS_CONFIG_LEN` is `97`, and consumers index by inverse scale factor offset. Missing, reordered, or extra entries would silently map scale factors to the wrong hardware coefficients.
- The line range ends inside the entry for scale factor `32 / (32 + 86)`. Any analysis of this chunk alone cannot validate that entry's vertical arrays, pattern, length, enable flags, or closing braces.
- The table is dense numeric hardware data with no local validation. Compiler type checks confirm field widths only indirectly; semantic errors in coefficients or patterns would likely appear as image quality or hardware pipeline failures.
- Coefficients are stored in signed 8-bit ABI fields. Values in this chunk fit that shape, but accidental edits outside the `s8` range would truncate or warn depending on compiler settings.
- `sample_patrn_length` is later copied into 9-bit packed bitfields. Visible lengths fit, but future edits must stay within the ABI's 9-bit capacity.
- Many initializers rely on omitted array elements being zero. A mechanical rewrite that expands or reshapes the arrays could change firmware-visible reserved or unused phases.
- The `X` macro is defined here but only used later in the file. Within this chunk it is dead-looking context; deleting it based on this chunk alone would break later default-table initializers.

## Unresolved Cross-Chunk References

- The `imgu_css_bds_configs` initializer continues after line 8066. The final 11 BDS entries and the end of the partial `32 / (32 + 86)` entry are outside this chunk.
- The scale-factor-86 entry is incomplete in this range: `.ver_phase_arr`, `.ptrn_arr`, `.sample_patrn_length`, `.hor_ds_en`, `.ver_ds_en`, and the entry terminator are not visible.
- Later constants in `ipu3-tables.c`, including scaler downscale coefficient tables, GDC LUTs, XNR3 defaults, and many IPU3 UAPI default parameter blocks, are not part of this chunk.
- The actual users of `imgu_css_bds_configs` are in `ipu3-css-params.c`, outside the chunk. This report uses those references only to explain the visible table's runtime role.
