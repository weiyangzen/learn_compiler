# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c

Source group: `group-001376-c76fb78bfbc9`
Grouped report: `Docs/researches/groups/group-001376-c76fb78bfbc9_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_plane.c`
- Purpose: Plane-format/modifier enumeration, framebuffer pin/unpin, DC plane buffer/scaling setup, atomic validation, cursor fast paths, and plane property/state management.
- Important symbols/config: Format lists (`rgb_formats`, `overlay_formats`, `video_formats`, `cursor_formats`); modifier builders per ASIC family (`amdgpu_dm_plane_add_gfx9/10/11/12_modifiers()`); buffer attribute fill path `amdgpu_dm_plane_fill_plane_buffer_attributes()`; atomic helpers `amdgpu_dm_plane_atomic_check()` and async cursor/overlay checks; color management splits on `AMD_PRIVATE_COLOR`.
- Dependencies/integration: Bridges DRM plane state and framebuffer/modifier semantics to DC plane state (`dc_tiling_info`, `dc_plane_dcc_param`, `dc_scaling_info`, `dc_validate_plane()`), and relies heavily on amdgpu BO pinning/GART allocation and ASIC family/IP version checks.
- Risks/study notes: Modifier/DCC validation is highly ASIC-specific and easy to regress; framebuffer prepare/cleanup owns BO pinning lifetime and must match async update behavior; scaling code includes known hardware workaround for non-zero NV12 source offsets on DCN1.x; `format_mod_supported()` encodes policy not directly derived from hardware caps, so userspace-visible behavior can drift from DC support.
