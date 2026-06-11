# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.h

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.h`
- Purpose: tiny declaration header for Aldebaran-specific debug helpers.
- Important symbols/configuration: exports `kgd_aldebaran_enable_debug_trap` and `kgd_aldebaran_set_wave_launch_mode`.
- Dependencies/integration: consumed by other ASIC backends, notably the 9.4.3 variant, to reuse Aldebaran trap behavior.
- Risks/study notes: no visible include guard or type includes in the snippet, so it relies on inclusion order and prior visibility of `struct amdgpu_device`.
