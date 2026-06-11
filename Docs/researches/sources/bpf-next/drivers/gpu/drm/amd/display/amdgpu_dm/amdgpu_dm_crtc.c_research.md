# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crtc.c

Source group: `group-001374-ada5817b1435`
Grouped report: `Docs/researches/groups/group-001374-ada5817b1435_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crtc.c`
- Purpose: implements the DRM CRTC side of AMD DM: vblank handling, VRR/vupdate IRQ control, self-refresh policy, atomic CRTC state lifecycle, active-plane counting, validation, and CRTC object initialization.
- Important symbols: `amdgpu_dm_crtc_handle_vblank()`, `amdgpu_dm_crtc_set_panel_sr_feature()`, `amdgpu_dm_crtc_set_vupdate_irq()`, `amdgpu_dm_crtc_enable_vblank()`, `amdgpu_dm_crtc_disable_vblank()`, `amdgpu_dm_crtc_helper_atomic_check()`, `idle_create_workqueue()`, and `amdgpu_dm_crtc_init()`. The file also defines DRM CRTC funcs/helper funcs and a default ISM hysteresis configuration.
- Dependencies: DRM vblank/atomic helpers, AMD DC, PSR/replay helpers, DM plane init, trace/debugfs support, and CRC helpers under secure-display builds. It uses `amdgpu_irq_get/put()` for CRTC/pageflip/vline0 interrupts and DC validation through `dc_validate_stream()`.
- Integration role: this is the primary DRM-to-DM CRTC glue. Atomic check enforces primary-plane presence, restricts async flips to `UPDATE_TYPE_FAST`, pulls in the primary plane during VRR, updates active-plane counts, and validates the attached DC stream. Init wires primary/cursor planes, state reset, color management exposure, and ISM state.
- Self-refresh/idle notes: `amdgpu_dm_crtc_set_panel_sr_feature()` ties replay/PSR enablement to vblank usage, VRR state, idle eligibility, and secure-display CRC windows. `amdgpu_dm_idle_worker()` periodically disables then re-enables idle optimizations after HPD detection delays, but exits when active displays or PSR state make the optimization unsafe.
- Risks: `amdgpu_dm_crtc_set_vblank()` performs several interrupt get/put operations in sequence without visible unwind on intermediate failure, so partial enable/disable state is possible if a later step fails. Vblank-control accounting is deferred through a workqueue, which means `active_vblank_irq_count` changes asynchronously relative to the DRM callback that requested them. Color-management support is hardware-gated: CRTC degamma is intentionally disabled on DCE and DCN 4.0.1.
