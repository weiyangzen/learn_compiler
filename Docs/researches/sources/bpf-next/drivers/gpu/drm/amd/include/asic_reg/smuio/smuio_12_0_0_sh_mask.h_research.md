# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_sh_mask.h

Source group: `group-001549-3efc62ff02fb`
Grouped report: `Docs/researches/groups/group-001549-3efc62ff02fb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_12_0_0_sh_mask.h`
- Purpose: field definitions for the two SMUIO 12.0.0 power/GFX status registers.
- Important symbols/configuration: `SMUIO_GFX_MISC_CNTL__PWR_GFXOFF_STATUS` and `PWR_MISC_CNTL_STATUS__PWR_GFXOFF_STATUS` both use mask `0x00000006` at shift `1`; `PWR_MISC_CNTL_STATUS` also has `PWR_GFX_RLC_CGPG_EN` at bit 0.
- Dependencies: paired with `smuio_12_0_0_offset.h`.
- Integration role: lets code decode whether graphics-off is active and whether RLC CGPG is enabled, from two related but distinct registers.
- Risks: identical `PWR_GFXOFF_STATUS` encoding appears in two different registers, which is convenient but can hide semantic differences if callers treat them as interchangeable. Only visible fields are defined; consumers must not assume the rest of the register layout.
- Study notes: this header is unusually compact and useful for understanding the naming convention: subsystem prefix, register name, then field name with `__SHIFT`/`__MASK`.
