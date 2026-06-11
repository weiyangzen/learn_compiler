## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/nbio/nbio_6_1_sh_mask.h`

This chunk is a partial view of an AMDGPU register shift/mask header for NBIO 6.1. It contains only preprocessor definitions for bitfield extraction/insertion, not executable logic. The visible macros describe `DATA` fields for many `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_*` registers, apparently raw common digital memory entries for an E12MP PHY block.

Important visible symbol pattern:

- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN{N}_B{bank}_R{row}__DATA__SHIFT`
- `DWC_E12MP_PHY_X4_NS_X4_2_RAWCMNX_DIG_MEM_CMN{N}_B{bank}_R{row}__DATA_MASK`

Every visible `DATA` field uses:

```c
#define ...__DATA__SHIFT 0x0
#define ...__DATA_MASK   0xFFFFL
```

So the visible `DATA` field occupies bits `[15:0]` with no shift. The chunk covers the tail of `CMN2_B1`, then `CMN2_B2` through `CMN2_B7`, `CMN3_B0` through `CMN3_B7`, `CMN4_B0` through `CMN4_B7`, and part of `CMN5` up to a truncated `CMN5_B6_R13` entry.

Dependencies are implicit: no includes, guards, functions, or types are visible here. These macros are normally consumed by AMDGPU/DRM register access code and paired with register address headers so call sites can mask or position field values consistently when programming hardware registers.

Integration role: this file is ABI/hardware-interface metadata. It gives C code stable symbolic names for hardware bit layouts, reducing magic constants in NBIO/PHY setup, diagnostics, or low-level register programming paths.

Risks and caveats:

- The chunk begins and ends mid-file; license, header guard, nearby register offsets, and generation provenance are not visible.
- The first visible line is truncated, so at least one macro name is incomplete in the provided view.
- The file is highly repetitive and likely generated; manual edits are risky because one wrong bank/row/mask macro could silently corrupt hardware register access.
- All visible masks are `0xFFFFL`; code using these should still avoid assuming neighboring registers outside this chunk share the same layout.
- The `L` suffix gives the mask type `long`, which is typical in these generated headers but can matter in mixed-width expressions.

Study notes: read each macro name structurally. `CMN`, `B`, and `R` appear to encode common-memory group, bank, and row/register index. For visible entries, field extraction is simply `reg & 0xFFFFL`; field insertion should preserve upper bits unless the caller intends to overwrite the whole register.
