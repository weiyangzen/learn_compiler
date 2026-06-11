## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c`

**Purpose**
This chunk is the core of AMDGPU’s Display Manager (`amdgpu_dm`), the bridge between DRM/KMS and AMD Display Core (`dc`). It covers most of the driver’s orchestration layer: firmware bring-up, DMUB/DMCU setup, DRM object creation, IRQ registration/handling, connector detection, backlight control, suspend/resume, GPU-reset recovery, and translation of DRM state into DC stream/plane state.

**Important symbols / configuration**
- Lifecycle and IP-block hooks:
  `dm_early_init`, `dm_sw_init`, `dm_hw_init`, `dm_late_init`, `dm_suspend`, `dm_resume`, `dm_hw_fini`, `dm_sw_fini`, `amdgpu_dm_init`, `amdgpu_dm_fini`, exported through `amdgpu_dm_funcs` and `dm_ip_block`.
- DRM/KMS integration:
  `amdgpu_dm_mode_funcs`, `amdgpu_dm_mode_config_helperfuncs`, `amdgpu_dm_mode_config_init`, `amdgpu_dm_initialize_drm_device`, `amdgpu_dm_destroy_drm_device`.
- Atomic private state:
  `dm_atomic_get_state`, `dm_atomic_create_state`, `dm_atomic_duplicate_state`, `dm_atomic_destroy_state`. DM keeps a private `dc_state` alongside DRM atomic state.
- Firmware / microcontroller paths:
  `dm_init_microcode`, `load_dmcu_fw`, `dm_dmub_sw_init`, `dm_dmub_hw_init`, `dm_dmub_hw_resume`, plus many `MODULE_FIRMWARE(...)` declarations keyed by DCN/IP version.
- IRQ handlers:
  `dm_crtc_high_irq`, `dm_vupdate_high_irq`, `dm_pflip_high_irq`, `handle_hpd_irq`, `handle_hpd_rx_irq`, `dm_dmub_outbox1_low_irq`, plus ASIC-specific registration in `dce110_register_irq_handlers`, `dcn10_register_irq_handlers`, `register_outbox_irq_handlers`.
- Connector / hotplug / MST:
  `amdgpu_dm_update_connector_after_detect`, `register_hpd_handlers`, `detect_mst_link_for_all_connectors`, `s3_handle_mst`, `resume_mst_branch_status`, HDMI debounce via `hdmi_hpd_debounce_work`.
- Backlight / panel features:
  `amdgpu_dm_backlight_set_level`, `amdgpu_dm_register_backlight_device`, `setup_backlight_device`, `update_connector_ext_caps`, `dm_set_panel_type`, ABM sysfs `panel_power_savings`.
- Stream/plane translation:
  `create_stream_for_sink`, `create_validate_stream_for_sink`, `fill_stream_properties_from_drm_display_mode`, `fill_dc_plane_info_and_addr`, `fill_dc_plane_attributes`, `fill_dc_dirty_rects`.
- Feature/debug gates visible in this chunk:
  `amdgpu_dc_feature_mask`, `amdgpu_dc_debug_mask`, `amdgpu_sg_display`, `amdgpu_backlight`, `amdgpu_dm_abm_level`, `amdgpu_damage_clips`, `amdgpu_freesync_vid_mode`, plus compile-time gates like `CONFIG_DRM_AMD_SECURE_DISPLAY`, `CONFIG_ACPI`, `CONFIG_DRM_AMD_DC_FP`, `CONFIG_DEBUG_FS`.

**Dependencies**
- Heavy dependence on AMD Display Core / DAL types and services: `dc`, `dc_state`, `dc_stream_state`, `dc_link`, DMUB service, Freesync module, ABM/DMCU, link helpers, DSC helpers.
- Tight DRM integration: atomic helpers, connector/encoder/crtc hooks, MST manager, HDMI/DP infoframes, HDCP helpers, CEC notifier, writeback, backlight, privacy screen, audio component.
- Kernel subsystems used directly: workqueues, completions, mutex/spinlock synchronization, firmware loading, ACPI video, power-supply state, PCI quirks, component framework.

**Integration role**
- Creates and owns the display-side `dc` instance and all connector/CRTC/plane objects that expose it to DRM.
- Converts DRM modes, colorspace, HDR metadata, scaling, damage clips, and framebuffer layout into DC timing/plane structures.
- Manages out-of-band display firmware (`DMUB`, `DMCU`) and uses it for notifications, AUX/fused I/O, HPD, IPS, boot CRC, ABM, and USB4/DPIA behavior.
- Coordinates display state across boot, hotplug, suspend/resume, and GPU reset, including restoring cached DRM/DC state and re-registering interrupts/workqueues.
- Owns policy glue for advanced display features: VRR/FreeSync, PSR, Replay, DSC, MST VCPI slot assignment, HDCP, HDMI debounce, backlight AUX/PWM paths.

**Risks**
- Concurrency is the main hazard: code mixes `dc_lock`, `hpd_lock`, DRM `event_lock`, MST locks, workqueues, and completions. HPD/HPD-RX, VRR vblank handling, and DMUB notifications are all race-sensitive.
- ASIC/IP-version fanout is large. Many behavior switches depend on `amdgpu_ip_version()` or ASIC type, so regressions can be family-specific and hard to reason about.
- Lifetime management is manual for `dc_sink`, `dc_stream_state`, `dc_state`, BO allocations, and deferred work items; refcount leaks or double releases are plausible bug areas.
- Some IP-block hooks are placeholders (`dm_is_idle`, `dm_wait_for_idle`, `dm_soft_reset`, clock/power-gating setters), so this file is not a full hardware-management implementation.
- Several paths intentionally defer or fake detection (`emulated_link_detect`, HDMI debounce, MST sideband offload), which makes observable state depend on asynchronous follow-up work.

**Study notes**
- Best reading order for this chunk:
  `dm_early_init` -> `dm_sw_init`/`dm_dmub_sw_init` -> `amdgpu_dm_init` -> `amdgpu_dm_initialize_drm_device` -> IRQ handlers -> suspend/resume -> stream/plane conversion helpers.
- If tracing one user-visible path, follow:
  HPD interrupt -> `handle_hpd_irq[_helper]` -> `dc_link_detect` -> `amdgpu_dm_update_connector_after_detect` -> hotplug event.
- If tracing one modeset path, follow:
  connector mode validation -> `create_validate_stream_for_sink` -> `create_stream_for_sink` -> plane fill helpers -> DC atomic context.
- This is a partial view only: the chunk ends mid-function (`amdgpu_dm_get_native_mode`), so later connector/mode code and commit logic are not visible here.
