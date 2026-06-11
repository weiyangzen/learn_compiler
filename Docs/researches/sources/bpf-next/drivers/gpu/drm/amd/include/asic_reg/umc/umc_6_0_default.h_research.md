# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_default.h

Source group: `group-001557-a899aa19abef`
Grouped report: `Docs/researches/groups/group-001557-a899aa19abef_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/umc/umc_6_0_default.h`
- Purpose: default-reset values for a very small UMC 6.0 register subset.
- Important symbols/configuration: `mmUMCCH0_0_EccCtrl_DEFAULT = 0`, `mmUMCCH0_0_UMC_CONFIG_DEFAULT = 0x00000203`, `mmUMCCH0_0_UmcLocalCap_DEFAULT = 0`.
- Dependencies: complements the matching 6.0 offset and shift/mask headers.
- Integration role: useful for init code, sanity checks, or comparing live register state against expected defaults.
- Risks: only channel 0 defaults are listed even though the offset header exposes four channels; consumers must not assume symmetric defaults are spelled out here.
- Study notes: this file is value-only metadata; its meaning comes from the field macros in `umc_6_0_sh_mask.h`.
