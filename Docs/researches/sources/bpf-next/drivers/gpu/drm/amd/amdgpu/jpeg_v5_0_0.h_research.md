# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.h

Source group: `group-001349-8b7ef135de66`
Grouped report: `Docs/researches/groups/group-001349-8b7ef135de66_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.h`
- Purpose: tiny header for v5.0.0 export plus DPG SRAM register IDs.
- Important symbols: `vcnipJPEG_CGC_GATE`, `vcnipJPEG_CGC_CTRL`, `vcnipJPEG_SYS_INT_EN`, `vcnipUVD_NO_OP`, `vcnipJPEG_DEC_GFX10_ADDR_CONFIG`, and `jpeg_v5_0_0_ip_block`.
- Integration role: provides the SOC24 DPG programming constants used by `jpeg_v5_0_0_start_dpg_mode`.
- Study notes: these constants matter only for the indirect/direct DPG register programming path.
