# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pwr/pwr_10_0_sh_mask.h

Source group: `group-001526-8a664921345d`
Grouped report: `Docs/researches/groups/group-001526-8a664921345d_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/pwr/pwr_10_0_sh_mask.h`

Purpose: bitfield layout header for `PWR_MISC_CNTL_STATUS`, defining how to extract or set individual status/control fields for the `pwr_10_0` block.

Important symbols/configuration:
- `PWR_MISC_CNTL_STATUS__PWR_GFX_RLC_CGPG_EN__SHIFT` = `0x0`
- `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS__SHIFT` = `0x1`
- `PWR_MISC_CNTL_STATUS__PWR_GFX_RLC_CGPG_EN_MASK` = `0x00000001L`
- `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS_MASK` = `0x00000006L`

Dependencies:
- Depends conceptually on `pwr_10_0_offset.h` for the register address.
- Intended for use with generic bitfield operations in driver code, though no helpers are shown here.

Integration role:
- Enables callers to decode whether RLC CGPG is enabled and to inspect the `GFXOFF` status bits from `PWR_MISC_CNTL_STATUS`.
- The `GFXOFF` field spans bits 1-2 (`MASK 0x6` with `SHIFT 0x1`), so consumers must shift after masking rather than treat it as boolean.

Risks:
- `PWR_GFXOFF_STATUS_MASK` covers two bits, which is easy to misread as a single flag if callers only test nonzero.
- The `L` suffix fixes constant type width expectations somewhat, but code mixing 32-bit and wider register values still needs careful casting.

Study notes:
- This header is purely descriptive and likely generated from ASIC register specs.
- The naming convention is consistent with AMD register headers: `REGISTER__FIELD__SHIFT/MASK`, which is useful for scripting or automated decoding.
