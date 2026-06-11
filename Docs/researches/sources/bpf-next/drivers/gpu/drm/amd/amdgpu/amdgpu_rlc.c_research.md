# Research: sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rlc.c

Source group: `group-001329-13893e3019c1`
Grouped report: `Docs/researches/groups/group-001329-13893e3019c1_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/amdgpu/amdgpu_rlc.c`
Purpose: implements generic RLC support for safe mode transitions, save/restore and clear-state BO allocation, CP table construction from firmware, cleanup, and parsing multiple RLC firmware-header versions. Important symbols are `amdgpu_gfx_rlc_enter_safe_mode`, `amdgpu_gfx_rlc_exit_safe_mode`, `amdgpu_gfx_rlc_init_{sr,csb,cpt}`, `amdgpu_gfx_rlc_setup_cp_table`, `amdgpu_gfx_rlc_fini`, and `amdgpu_gfx_rlc_init_microcode` with its v2.0-v2.5 helpers. Dependencies/integration: uses `adev->gfx.rlc.funcs`, several firmware headers (`gfx_firmware_header_v1_0`, `rlc_firmware_header_v2_x`), BO allocation helpers, and PSP firmware accounting via `adev->firmware.ucode[]`. Risks/study notes: parsing is version-gated but mostly optimistic about header layout, CP table setup assumes specific firmware blobs for CE/PFP/ME/MEC slots, and failure paths call `amdgpu_gfx_rlc_fini`, so partial initialization order matters.
