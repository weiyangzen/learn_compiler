# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc_v1_0.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc_v1_0.h`
- Purpose: public interface for soc_v1_0 common support and XCC/MID register normalization helpers.
- Important symbols/configuration: `soc_v1_0_common_ip_block`, `soc_v1_0_grbm_select`, `soc_v1_0_init_soc_config`, `soc_v1_0_normalize_xcc_reg_range`, `soc_v1_0_mid1_reg_range`, `soc_v1_0_normalize_xcc_reg_offset`, `soc_v1_0_normalize_reg_offset`, `soc_v1_0_encode_ext_smn_addressing`.
- Dependencies: consumed by family-specific GFX/SDMA/SoC code that needs partition-aware register handling.
- Integration role: advertises the helpers needed to translate globally encoded register addresses into local XCC/MID offsets and to initialize multi-die SoC topology.
- Risks: the normalization helpers embody addressing assumptions from `soc_v1_0.c`; any hardware layout change requires synchronized updates here and in callers.
- Study notes: this header signals that soc_v1_0 is not just another init file; it exposes reusable topology/address-space logic.
