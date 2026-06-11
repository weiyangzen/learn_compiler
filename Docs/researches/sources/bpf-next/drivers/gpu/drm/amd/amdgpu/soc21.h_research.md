# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc21.h

Source group: `group-001360-c62ba804c705`
Grouped report: `Docs/researches/groups/group-001360-c62ba804c705_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/soc21.h`
- Purpose: minimal public interface for SOC21 common support.
- Important symbols/configuration: `soc21_common_ip_block` declaration and `soc21_grbm_select`.
- Dependencies: depends on `struct amdgpu_device` and the common IP-block registration model defined elsewhere.
- Integration role: allows other GFX11-era modules to reference SOC21 common init and GRBM queue/pipe selection.
- Risks: tiny header, but `soc21_grbm_select` bakes a 4-argument API unlike soc15/soc_v1_0 XCC-aware variants; callers must use the right family-specific helper.
- Study notes: useful mostly for cross-file linkage, not behavior.
