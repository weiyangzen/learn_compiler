# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crc.c

Source group: `group-001374-ada5817b1435`
Grouped report: `Docs/researches/groups/group-001374-ada5817b1435_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_crc.c`
- Purpose: implements CRC source selection, CRC IRQ reporting, and optional secure-display CRC-window workflows for AMD display pipes.
- Important symbols: `pipe_crc_sources[]`, `dm_parse_crc_source()`, `amdgpu_dm_crtc_verify_crc_source()`, `amdgpu_dm_crtc_configure_crc_source()`, `amdgpu_dm_crtc_set_crc_source()`, and `amdgpu_dm_crtc_handle_crc_irq()` form the normal CRC path. Under `CONFIG_DRM_AMD_SECURE_DISPLAY`, `update_phy_id_mapping()`, `get_phy_id()`, `amdgpu_dm_forward_crc_window()`, `amdgpu_dm_crtc_notify_ta_to_read()`, and `amdgpu_dm_crtc_handle_crc_window_irq()` manage ROI-based secure-display CRC transport.
- Dependencies: DRM CRTC/vblank/commit helpers, DP AUX CRC helpers (`drm_dp_start_crc`, `drm_dp_stop_crc`), DC stream CRC configuration/getters, PSR/replay control, and secure-display PSP/TA plumbing.
- Integration role: CRC source changes take the CRTC mutex, wait for in-flight commit programming, enable/disable vblank references, configure DC stream CRC generation, optionally start/stop DP receiver-side CRC, and store the active source in `acrtc->dm_irq_params.crc_src`. IRQ handlers then read CRCs and publish them through DRM.
- Risks: two visible logic hazards stand out. First, `wait_for_completion_interruptible_timeout(&commit->hw_done, 10 * HZ)` branches to cleanup on any nonzero return, which includes successful completion; that appears to short-circuit the rest of CRC source reconfiguration. Second, the disable path checks `dm_is_crc_source_dprx(source)` before calling `drm_dp_stop_crc(aux)`, but `source` is the new requested source, so disabling from DPRX to `none` will likely skip the stop call.
- Secure-display notes: PHY-ID mapping sorts connectors first by link encoder instance, then MST topology depth/RAD path. ROI updates and TA notifications are intentionally deferred through workqueues, with per-window frame skipping to avoid reading transient CRCs immediately after reconfiguration. Locking is intricate across `mode_config.mutex`, `event_lock`, `dc_lock`, and PSP securedisplay mutexes.
