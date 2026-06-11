# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_sh_mask.h

Source group: `group-001549-3efc62ff02fb`
Grouped report: `Docs/researches/groups/group-001549-3efc62ff02fb_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_11_0_6_sh_mask.h`
- Purpose: companion bitfield header for the tiny 11.0.6 ROM-related offset set.
- Important symbols/configuration: defines fields for `CGTT_ROM_CLK_CTRL0`, `ROM_INDEX`, and `ROM_DATA`. `CGTT_ROM_CLK_CTRL0` exposes clock-gating timing and override bits; `ROM_DATA` is full-width `0xFFFFFFFF`. `ROM_INDEX` uses a `0x01FFFFFF` mask, which is a 25-bit index field.
- Dependencies: paired with `smuio_11_0_6_offset.h`; without offsets, these masks are not actionable.
- Integration role: provides the bit-level contract for ROM indexed access and ROM clock control on SMUIO 11.0.6.
- Risks: the `ROM_INDEX` field width differs from the 11.0.0 mask header’s `0x00FFFFFF` ROM index definition, so cross-version reuse is unsafe even for apparently similar register names.
- Study notes: this file is a good example of how the generated headers separate “where the register lives” from “how its fields are packed.”
