# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crc.h

Source group: `group-001374-ada5817b1435`
Grouped report: `Docs/researches/groups/group-001374-ada5817b1435_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crc.h`
- Purpose: public declarations for DM CRC support, including debugfs-facing CRC source control and secure-display CRC window data structures.
- Important symbols: `enum amdgpu_dm_pipe_crc_source`, inline helper `amdgpu_dm_is_valid_crc_source()`, and the secure-display types `struct phy_id_mapping`, `struct crc_data`, `struct crc_info`, `struct crc_window_param`, `struct secure_display_crtc_context`, and `struct secure_display_context`.
- Configuration surface: under `CONFIG_DRM_AMD_SECURE_DISPLAY`, the header exposes two secure-display modes (`LEGACY_MODE`, `DISPLAY_CRC_MODE`) and fixed-size arrays keyed by `MAX_CRTC` and `MAX_CRC_WINDOW_NUM`.
- Integration role: provides the types embedded in `struct amdgpu_display_manager` and declares the runtime hooks used by the CRTC and IRQ code (`amdgpu_dm_crtc_set_crc_source`, `...handle_crc_irq`, `...handle_crc_window_irq`, `...secure_display_create_contexts`).
- Build behavior: functions are compiled out behind `CONFIG_DEBUG_FS` and `CONFIG_DRM_AMD_SECURE_DISPLAY`, with macro stubs used otherwise.
- Risks and study notes: the secure-display context is array-sized and statically bounded, so connector/CRTC scaling assumptions are explicit. Macro stubs are intentionally loose; callers must already be correctly gated because some stubs expand to empty statements rather than typed no-op functions.
