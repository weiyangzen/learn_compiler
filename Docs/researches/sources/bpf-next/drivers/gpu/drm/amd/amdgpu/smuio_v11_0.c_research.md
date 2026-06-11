# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v11_0.c`
Purpose: provides SMUIO v11 function table for ROM register offsets and ROM clock-gating state control.  
Important symbols/configuration: `smuio_v11_0_get_rom_index_offset()`, `smuio_v11_0_get_rom_data_offset()`, `smuio_v11_0_update_rom_clock_gating()`, `smuio_v11_0_get_clock_gating_state()`, exported as `smuio_v11_0_funcs`.  
Dependencies/integration role: used by higher-level amdgpu SMUIO abstraction to hide per-generation register layout.  
Risks/study notes: APU paths intentionally no-op, and clock gating only applies if `AMD_CG_SUPPORT_ROM_MGCG` is present.
