# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crtc.h

Source group: `group-001374-ada5817b1435`
Grouped report: `Docs/researches/groups/group-001374-ada5817b1435_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crtc.h`
- Purpose: declaration header for DM CRTC helpers and lifecycle hooks.
- Important symbols: prototypes for panel self-refresh policy, vblank/vupdate handling, VRR state queries, vblank enable/disable, modeset requirement check, and `amdgpu_dm_crtc_init()`.
- Dependencies: references `struct amdgpu_display_manager`, `struct amdgpu_crtc`, `struct dc_stream_state`, and DRM CRTC state types supplied by the wider DM codebase.
- Integration role: gives other DM files a narrow interface to CRTC-specific behavior without exposing implementation details from `amdgpu_dm_crtc.c`.
- Risks and study notes: the header is straightforward; the main design signal is that most CRTC behavior is owned centrally in `amdgpu_dm_crtc.c`, while consumers interact only through these coarse-grained hooks.
