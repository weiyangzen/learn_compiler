# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c

Source group: `group-001319-f489da0b73c4`
Grouped report: `Docs/researches/groups/group-001319-f489da0b73c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_aldebaran.c`
- Purpose: Aldebaran-specific `kfd2kgd_calls` wiring, mainly around debug-trap control and address-watch programming.
- Important symbols/configuration: `kgd_aldebaran_enable_debug_trap`, `kgd_aldebaran_disable_debug_trap`, `kgd_aldebaran_validate_trap_override_request`, `kgd_aldebaran_set_wave_launch_trap_override`, `kgd_aldebaran_set_wave_launch_mode`, `kgd_gfx_aldebaran_set_address_watch`, and `aldebaran_kfd2kgd`.
- Dependencies/integration: reuses generic GFX9 helpers and Arcturus SDMA helpers; depends on `gc_9_4_2_*` register definitions and `KFD_DBG_TRAP_*` ioctl mask values.
- Risks/study notes: most trap helpers only build register images rather than performing locking/MMIO; watch mask uses `>> 6` here, unlike later 9.4.3 code; `restore_dbg_registers` and `keep_trap_enabled` are explicitly ignored.
