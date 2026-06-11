# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v9_0.c

Source group: `group-001359-051dd6eeafd2`
Grouped report: `Docs/researches/groups/group-001359-051dd6eeafd2_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/smuio_v9_0.c`
Purpose: SMUIO v9 implementation for ROM register offsets and ROM clock-gating management.  
Important symbols/configuration: same pattern as later generations: `get_rom_index_offset`, `get_rom_data_offset`, `update_rom_clock_gating`, `get_clock_gating_state`, exported as `smuio_v9_0_funcs`.  
Dependencies/integration role: older SOC15-era SMUIO backend for common ROM-access/CG code.  
Risks/study notes: APU paths are excluded, and the function table is limited to ROM/CG responsibilities.
