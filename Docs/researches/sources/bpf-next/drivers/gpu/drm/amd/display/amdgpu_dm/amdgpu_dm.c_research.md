# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c/chunk-d3bbd73cfbdc-00001-of-00002_research.md` |
| 2 | 262144-421440 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c/chunk-d3bbd73cfbdc-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-d3bbd73cfbdc-00001-of-00002`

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

### Chunk 2: `chunk-d3bbd73cfbdc-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c`

- **Purpose:** This chunk is the DRM-display-manager core for AMD display bring-up and atomic updates. It covers connector mode discovery (`amdgpu_dm_connector_get_modes()` and helpers), connector/encoder initialization, DDC/I2C/CEC plumbing, FreeSync/VRR capability parsing and packet generation, atomic check/state construction, atomic commit of streams and planes, writeback/audio/HDCP side effects, and DMUB-based AUX/EDID helper paths.

- **Important symbols/configuration:** `common_modes[]` plus `amdgpu_dm_create_common_mode()`/`amdgpu_dm_connector_add_common_modes()` synthesize fallback panel modes below native resolution for eDP/LVDS. `amdgpu_dm_connector_ddc_get_modes()` sorts EDID-derived modes before `amdgpu_dm_get_native_mode()`, then restores FreeSync caps. `add_fs_modes()` injects extra driver modes by stretching `vtotal` to common refresh rates within `[min_vfreq, max_vfreq]`; gated by `amdgpu_freesync_vid_mode`, VRR support, analog restrictions, and a `>10 Hz` range check. `amdgpu_dm_connector_init_helper()` attaches many DRM properties based on connector type: scaling, underscan, broadcast RGB, max bpc, content type, colorspace, HDR metadata, VRR capable, content protection, panel type, privacy screen. Hardware/feature gating is heavily ASIC- and config-dependent via `IP_VERSION(...)`, `CONFIG_DRM_AMD_SECURE_DISPLAY`, `CONFIG_DRM_AMD_DC_FP`, `DC_DISABLE_HDMI_CEC`, and runtime flags like `amdgpu_hdmi_hpd_debounce_delay_ms`.

- **Dependencies:** The code is tightly coupled to DRM/KMS (`drm_connector`, `drm_atomic_state`, MST helpers, writeback, privacy screen, panel orientation), AMD DC (`dc_stream_state`, `dc_state`, `dc_validate_global_state()`, VRR/PSR/Replay controls), DMUB/DMCU command transport, HDCP workqueues, audio ELD notification, runtime PM, and Linux I2C/CEC subsystems. Visible helper calls such as `fill_dc_plane_attributes()`, `create_validate_stream_for_sink()`, `update_planes_and_stream_adapter()`, and `mod_freesync_*()` show that this file is orchestrating lower layers rather than implementing timing math or packet formats itself.

- **Integration role:** `amdgpu_dm_atomic_check()` is the main bridge from DRM atomic state to DC validation. It normalizes z-order, decides cursor mode (`DM_CURSOR_NATIVE_MODE` vs `DM_CURSOR_OVERLAY_MODE`), removes/adds planes and streams in DC state, handles MST/DSC implications, optionally takes the global modeset lock, and marks the commit as `UPDATE_TYPE_FULL` or `UPDATE_TYPE_FAST`. `amdgpu_dm_atomic_commit_tail()` then commits the prepared `dc_state`, updates HDCP, applies non-modeset stream changes (scaling/ABM/HDR/colorspace), enables interrupts, handles VRR transitions, commits planes/cursors/writeback/audio, restores backlight, completes events, waits for flips, and drops PM references. This chunk is therefore on the hot path for both full modesets and fast flips.

- **VRR/FreeSync/PSR/Replay behavior:** `update_stream_irq_parameters()` builds per-CRTC VRR config for IRQ-time use; `update_freesync_state_on_stream()` rebuilds adaptive sync / VRR info packets during primary-plane flips and writes them back into both stream and CRTC IRQ state. `amdgpu_dm_handle_vrr_transition()` explicitly pins vblank handling while VRR is active. Self-refresh entry is coordinated by `amdgpu_dm_enable_self_refresh()`, which mixes update type, VRR state, dirty-rect stability, secure-display checks, PSR-SU, and replay enablement. EDID parsing for FreeSync comes from DisplayID monitor ranges, HDMI AMD VSDB parsing, and optional MCCS probes in `amdgpu_dm_update_freesync_caps()`.

- **Risks / notable edge cases:** This code is concurrency-heavy: it mixes `dc_lock`, `event_lock`, HDCP/audio locks, delayed work, completions, and runtime PM in commit paths. Fast-update eligibility is conservative and scattered across `should_reset_plane()`, `amdgpu_dm_crtc_mem_type_changed()`, and async-flip checks. Two visible spots merit extra scrutiny: `amdgpu_dm_crtc_mem_type_changed()` fetches both “new” and “old” plane state with `drm_atomic_get_plane_state()`, which looks inconsistent with the intended comparison; and `dm_crtc_get_cursor_mode()` switches to overlay only when both cursor width and height scale differ from the underlying plane (`&&`), even though the comment describes any scale mismatch. The commit path also busy-waits around vblank in `amdgpu_dm_commit_planes()`, so timing-sensitive regressions here can affect flip latency.

- **Study notes:** If you are tracing the display pipeline, read this chunk in three passes: `amdgpu_dm_connector_get_modes()`/`amdgpu_dm_update_freesync_caps()` for discovery, `amdgpu_dm_atomic_check()` plus `dm_update_crtc_state()`/`dm_update_plane_state()` for state construction, and `amdgpu_dm_atomic_commit_tail()` plus `amdgpu_dm_commit_streams()`/`amdgpu_dm_commit_planes()` for hardware programming. For feature-specific study, the cursor-mode logic and the FreeSync/VRR packet/update path are especially dense and encode several hardware-generation-specific rules.
