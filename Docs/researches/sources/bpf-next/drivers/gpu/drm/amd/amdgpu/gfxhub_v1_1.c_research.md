# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c

Source group: `group-001346-5d70fa049aae`
Grouped report: `Docs/researches/groups/group-001346-5d70fa049aae_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c`
- Purpose: reads XGMI topology metadata from GFXHUB 1.1-era registers and populates `adev->gmc.xgmi`.
- Important symbols/config: `gfxhub_v1_1_get_xgmi_info`, ALDEBARAN-specific register aliases/macros, `PF_MAX_REGION`/`PF_LFB_REGION` extraction, `seg_size << 24`.
- Dependencies: uses `amdgpu_device`, `RREG32_SOC15`, `REG_GET_FIELD`, ASIC enums (`CHIP_VEGA20`, `CHIP_ARCTURUS`, `CHIP_ALDEBARAN`), and XGMI state fields under `adev->gmc`.
- Integration role: this is a helper backend, not full GART setup; later GMC code can call it to derive per-node VRAM segment placement.
- Risks: behavior is hardcoded to specific ASIC families; unsupported chips return `-EINVAL`. Register interpretation splits ALDEBARAN vs non-ALDEBARAN, so bad ASIC routing would corrupt topology.
- Study notes: the enable condition is `max_region || connected_to_cpu`, which means host-connected XGMI can force population even when `PF_MAX_REGION==0`.
