# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_6.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v13_0_6.c`
Purpose: minimal SMUIO v13.0.6 implementation exposing only ROM index/data register offsets.  
Important symbols/configuration: `smuio_v13_0_6_get_rom_index_offset()`, `smuio_v13_0_6_get_rom_data_offset()`, `smuio_v13_0_6_funcs`.  
Dependencies/integration role: provides just enough abstraction for ROM reads on this SMUIO revision.  
Risks/study notes: absence of clock-gating/topology helpers suggests either unsupported features or that they are handled elsewhere for this IP version.
