# Chunk Research: chunk_8f344f4b2fbe_0001

Source path: `sources/linux/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm.c`  
Line range: 1-8708

## Scope And Role

This chunk covers the first, large half of the AMDGPU Display Manager implementation. It introduces the DM bridge between DRM/KMS and AMD Display Core (DC), declares firmware names, registers the display IP block callbacks, initializes and tears down DC/DMUB/DMCU/display DRM objects, handles HPD/vblank/pageflip/DMUB interrupts, manages suspend/resume and GPU reset display state, builds DRM connectors/encoders/planes/CRTCs, exposes backlight and ABM controls, and converts DRM mode/plane/connector state into DC stream and plane state.

The requested range ends at line 8708 inside `amdgpu_dm_get_native_mode`; the helper's closing lines and the following common-mode generation code are outside this chunk.

## APIs And Entry Points

Display IP block lifecycle:

- `dm_early_init`, `dm_sw_init`, `dm_late_init`, `dm_hw_init`, `dm_hw_fini`, `dm_suspend`, `dm_resume`, `dm_sw_fini`, and `amdgpu_dm_early_fini` are wired into `amdgpu_dm_funcs`, which backs `dm_ip_block`.
- `amdgpu_dm_init` creates DC, initializes IRQ support, DMUB hardware, workqueues, FreeSync/color modules, HDCP, DMUB outbox notification handling, DRM objects, fake MST encoders, cursor dimensions, vblank support, and secure-display contexts.
- `amdgpu_dm_fini` reverses most of that state: workqueues, ISM, DRM private state, secure-display contexts, HDCP, DC callbacks and DMUB notification buffers, DMUB and boot CRC BOs, HPD RX workqueues, DC, CGS, FreeSync, and mutexes.
- `amdgpu_dm_initialize_drm_device` builds the KMS topology: mode config, planes, CRTCs, outbox IRQ, connectors, encoders, writeback connectors, boot-time link detection, backlight setup, PSR/Replay capability setup, panel orientation, and generation-specific IRQ handlers.

Firmware and DMUB/DMCU:

- `dm_init_microcode` selects a DMUB firmware image by DCE IP version and requests it.
- `load_dmcu_fw` requests older DMCU firmware for selected ASICs and records PSP firmware table entries.
- `dm_dmub_sw_init` creates `dmub_srv`, parses DMUB firmware metadata, calculates and allocates DMUB framebuffer windows, computes memory mapping, and optionally retrieves a VBIOS bounding box from DMUB.
- `dm_dmub_hw_init` copies firmware/VBIOS/BSS data into DMUB windows, initializes DMUB hardware, waits for auto-load, initializes DMCU/ABM where present, creates the DC DMUB service wrapper, and applies firmware-version sanity-check policy.
- `dm_dmub_hw_resume`, `dm_dmub_send_vbios_gpint_command`, and `dm_dmub_get_vbios_bounding_box` support resume and DMUB GPINT mailbox workflows.

Interrupt and event handlers:

- `dm_pflip_high_irq`, `dm_crtc_high_irq`, and `dm_vupdate_high_irq` deliver pageflip/vblank events, handle VRR-specific timestamp sequencing, update FreeSync BTR vmin/vmax, and work around missing flip interrupts when all planes are off.
- `dm_dcn_vertical_interrupt0_high_irq` is conditionally compiled for secure display CRC window handling.
- `dm_dmub_outbox1_low_irq` drains DMUB trace entries and notification messages, either invoking registered callbacks in IRQ context or queueing work.
- `dmub_aux_setconfig_callback`, `dmub_aux_fused_io_callback`, `dmub_hpd_callback`, `dmub_hpd_sense_callback`, and `dm_handle_hpd_work` process DMUB notifications.
- `handle_hpd_irq_helper`, `handle_hpd_irq`, `handle_hpd_rx_irq`, `schedule_hpd_rx_offload_work`, and `dm_handle_hpd_rx_offload_work` perform full HPD and HPD RX processing, including MST sideband events, automated DP tests, link-loss handling, HDMI debounce, HDCP CPIRQ, and DP CEC IRQ forwarding.
- `dce110_register_irq_handlers`, `dcn10_register_irq_handlers`, `register_outbox_irq_handlers`, and `register_hpd_handlers` bind hardware interrupt source IDs to DM/DC IRQ callbacks.

DRM/KMS object and state APIs:

- `amdgpu_dm_mode_config_init` installs mode config callbacks, initializes the DM atomic private object, creates properties, and initializes audio.
- `dm_atomic_get_state`, `dm_atomic_get_new_state`, `dm_atomic_create_state`, `dm_atomic_duplicate_state`, and `dm_atomic_destroy_state` own the private `dm_atomic_state` and its `dc_state`.
- `initialize_plane` creates DRM planes backed by `amdgpu_dm_plane_init`; `amdgpu_dm_crtc_init` is called from this chunk but implemented elsewhere.
- `amdgpu_dm_connector_funcs_reset`, `amdgpu_dm_connector_atomic_duplicate_state`, `amdgpu_dm_connector_atomic_set_property`, and `amdgpu_dm_connector_atomic_get_property` manage `dm_connector_state` fields for scaling, underscan, ABM, VCPI slots, and PBN.
- `amdgpu_dm_connector_detect`, `amdgpu_dm_connector_poll`, `amdgpu_dm_connector_mode_valid`, `amdgpu_dm_connector_atomic_check`, and `dm_encoder_helper_atomic_check` validate connector status, modes, HDR metadata changes, privacy/color/content changes, fixed-panel scaling, and MST bandwidth allocation.
- `amdgpu_dm_connector_late_register`, `amdgpu_dm_connector_unregister`, `amdgpu_dm_connector_destroy`, `amdgpu_dm_connector_funcs_force`, `create_eml_sink`, and `handle_edid_mgmt` register sysfs/AUX/debugfs resources, manage forced EDID sinks, and release connector resources.

Mode, stream, plane, and color conversion:

- `fill_dc_plane_info_and_addr`, `fill_dc_plane_attributes`, `fill_plane_color_attributes`, `fill_dc_dirty_rect`, and `fill_dc_dirty_rects` translate DRM framebuffer/plane state into DC plane format, tiling, address, scaling, blending, color space, color management, PSR dirty rectangles, and flip metadata.
- `fill_stream_properties_from_drm_display_mode`, `update_stream_scaling_settings`, `fill_audio_info`, `create_stream_for_sink`, `dm_validate_stream_and_context`, and `create_validate_stream_for_sink` translate DRM modes/connectors into DC streams, audio info, timing, output color space, DSC policy, VSC/HF-VSIF packets, and validation probes.
- `convert_color_depth_from_display_info`, `convert_dc_color_depth_into_bpc`, `adjust_colour_depth_from_display_info`, `get_output_color_space`, `get_output_content_type`, and `get_aspect_ratio` map DRM EDID/connector state into DC timing and output metadata.
- `get_highest_refresh_rate_mode` and `is_freesync_video_mode` support FreeSync video mode timing reuse by comparing modes that differ mainly in vertical timing.
- DSC helpers under `CONFIG_DRM_AMD_DC_FP` include `update_dsc_caps`, `apply_dsc_policy_for_edp`, `apply_dsc_policy_for_stream`, and `dm_update_mst_vcpi_slots_for_dsc`.

Backlight, panel, audio, and misc support:

- `amdgpu_dm_update_backlight_caps`, `get_brightness_range`, `convert_custom_brightness`, `convert_brightness_from_user`, `convert_brightness_to_user`, `amdgpu_dm_backlight_set_level`, `amdgpu_dm_backlight_get_level`, `amdgpu_dm_register_backlight_device`, and the backlight ops implement native eDP/LVDS backlight control over PWM or AUX.
- `panel_power_savings_show`, `panel_power_savings_store`, `amdgpu_dm_should_create_sysfs`, and `amdgpu_group` expose ABM panel power savings when allowed.
- `dm_set_panel_type`, `update_connector_ext_caps`, and `setup_backlight_device` derive eDP panel/backlight capabilities from VSDB, DPCD, luminance info, and panel quirks.
- `amdgpu_dm_audio_init`, `amdgpu_dm_audio_fini`, `amdgpu_dm_audio_component_get_eld`, and `amdgpu_dm_audio_eld_notify` expose HDMI/DP ELD data to the HDA audio component.
- `amdgpu_dm_fbc_init`, `dm_allocate_gpu_mem`, `dm_free_gpu_mem`, `amdgpu_dm_boot_time_crc_init`, `mmhub_read_system_context`, `detect_mst_link_for_all_connectors`, `resume_mst_branch_status`, `s3_handle_hdmi_cec`, `s3_handle_mst`, `amdgpu_dm_smu_write_watermarks_table`, and `dm_oem_i2c_hw_init` provide supporting allocation, MST, CEC, SMU, I2C, and memory-context setup.

## Control Flow

Boot sequencing starts with `dm_early_init`, which validates ATOM object-header availability, chooses legacy CRTC/HPD/DIG counts by ASIC or DCE IP version, installs `dm_display_funcs`, marks DC enabled, and requests DMUB firmware. `dm_sw_init` creates the CGS device, initializes the DM allocation list, initializes DMUB software state, and loads DMCU firmware if required. `dm_hw_init` then calls `amdgpu_dm_init`, initializes HPD, and registers OEM I2C if present. `dm_late_init` initializes ABM firmware support or DMUB ABM configuration and starts MST topology managers.

`amdgpu_dm_init` builds a `dc_init_data` structure from ASIC IDs, module parameters, debug masks, DMI quirks, MMIO offsets, DMUB-provided bounding-box data, SG display support, IPS defaults, and feature masks. After `dc_create`, it applies debug policy to the `dc` object, initializes DMUB hardware, calls `dc_hardware_init`, creates HPD/offload/work queues, configures APU address-space context, creates the FreeSync module, initializes color support, sets up HDCP and DMUB outbox callbacks, creates DRM objects, initializes vblank, and returns success. Any failure jumps to `amdgpu_dm_fini`.

DRM device initialization is topology-driven. Primary planes are created first in reverse order, then eligible overlay planes, then CRTCs. Outbox interrupts are registered for supported DCN IP versions before link objects are converted into writeback connectors or normal connector/encoder pairs. Each normal link is detected at boot, then `amdgpu_dm_update_connector_after_detect` updates `dc_sink`, EDID, CEC, FreeSync, backlight caps, and panel type. After all links are created and detected, DCE or DCN IRQ handlers are registered.

Runtime hotplug flow starts either from legacy HPD interrupts or DMUB outbox notifications. HPD callbacks locate the matching `amdgpu_dm_connector` by `dc_link`, take `hpd_lock`, reset HDCP state, detect connection type, optionally emulate forced connectors, debounce HDMI disconnect toggles, call `dc_link_detect`, update connector state, restore DRM connector state, and notify KMS hotplug listeners. HPD RX short pulses first call `dc_link_handle_hpd_rx_irq`; automated tests, MST sideband messages, and link-loss work are deferred to per-link workqueues, while sink-status changes may trigger full link detection and hotplug events in the IRQ handler tail.

Vblank/pageflip flow is split for fixed refresh and VRR. `dm_pflip_high_irq` consumes `amdgpu_crtc->event`, sends or queues the vblank event depending on whether VRR is in front porch, updates `last_flip_vblank`, and clears `pflip_status`. `dm_crtc_high_irq` handles writeback completion, vblank delivery for non-VRR, CRC work, FreeSync BTR updates, vmin/vmax scheduling, and the no-active-plane pageflip fallback. `dm_vupdate_high_irq` handles VRR vblank delivery after front porch and BTR update ordering for older ASICs.

Suspend/resume has two paths. Normal S3/S4 suspend caches a DRM atomic state, suspends CEC/MST, disables IRQs and ISM, flushes HPD RX work, powers DC and DMUB down, and may allow IPS in S0ix. Normal resume recreates the private `dc_state`, resumes DMUB/outbox/DC/ISM/IRQs, restores CEC/MST, redetects links, updates connectors, resumes the cached atomic state, probes MST topology, resumes late IRQs, writes watermarks, and emits a hotplug event. GPU-reset suspend instead snapshots `dc->current_state`, disables pflip/vblank/vupdate interrupts, commits zero streams, and suspends IRQs; reset resume reinitializes DMUB/DC, restores streams and planes from the cached DC state, re-enables interrupts, releases cached DC state, and reapplies backlight.

Mode validation and stream creation flow from DRM to DC. `amdgpu_dm_connector_mode_valid` may create an emulated EDID sink for forced connectors, duplicates the mode, sets CRTC info, and calls `create_validate_stream_for_sink`. That function creates a DC stream, validates it, validates MST mode support if applicable, validates a temporary stream-plus-plane DC context, and retries with lower bpc. For selected bandwidth failures it recursively retries YUV422 and then YUV420. Atomic connector/encoder checks separately force modesets for privacy, colorimetry, content type, HDR entry/exit, fixed-panel scaling, and MST VCPI allocation.

Plane update flow maps DRM plane state to DC state by choosing a DC surface pixel format, rotation, color attributes, tiling/address/DCC information, blending, scaling rectangles, color-management transfer state, layer index, and dirty rectangles. Dirty rectangle handling uses full-frame updates for cursor planes, rotations, unsupported damage policies, too many clips, or PSR/MPO cases that cannot be represented within `DC_MAX_DIRTY_RECTS`.

## State

Major state owned or mutated in this chunk:

- `adev->dm.dc`, `dmub_srv`, `dmub_fb_info`, `dmub_fw`, `fw_dmcu`, `dmub_bo`, `dmub_notify`, `fused_io`, `dmcub_fw_version`, `dmcu_fw_version`, `fw_inst_size`, and `bb_from_dmub` hold Display Core and firmware/DMUB resources.
- `adev->dm.ddev`, `adev->dm.adev`, `cgs_device`, `da_list`, and `dc_lock`/`audio_lock`/`dpia_aux_lock` provide the DM driver context and synchronization.
- `adev->mode_info.num_crtc`, `num_hpd`, `num_dig`, `gpu_vm_support`, `funcs`, `planes`, and DRM mode config fields are initialized based on ASIC capabilities.
- `adev->dm.atomic_obj` owns a private DRM atomic object whose state wraps a `struct dc_state *context`; duplicated states clone DC contexts and destruction releases them.
- Interrupt state lives in `adev->dm.vblank_params`, `vupdate_params`, `pflip_params`, `vline0_params`, `dmub_outbox_params`, registered `amdgpu_irq_src` objects, and per-CRTC `dm_irq_params`.
- Connector state includes `dc_link`, `dc_sink`, `dc_em_sink`, `drm_edid`, `timing_requested`, `timing_changed`, `fake_enable`, `hpd_lock`, `mst_mgr`, `mst_root`, `mst_output_port`, `dm_dp_aux`, `notifier`, `hdmi_hpd_debounce_work`, `hdmi_prev_sink`, `bl_idx`, FreeSync mode cache, DSC settings, and YUV force flags.
- Backlight state is stored in `backlight_caps[]`, `backlight_dev[]`, `backlight_link[]`, `brightness[]`, `actual_brightness[]`, and `num_of_edps`.
- Suspend/reset state uses `dm->cached_state` for DRM atomic suspend and `dm->cached_dc_state` for GPU-reset DC restoration.
- HPD RX workqueue state is per-link: `hpd_rx_offload_wq[]`, `aconnector`, flags for in-progress MST message and link-loss handling, and workqueue/spinlock objects.
- Audio state includes `mode_info.audio`, `dm.audio_component`, `dm.audio_registered`, and per-connector `audio_inst`.
- Several module parameters and global masks control behavior: `amdgpu_dc_feature_mask`, `amdgpu_dc_debug_mask`, `amdgpu_sg_display`, `amdgpu_audio`, `amdgpu_backlight`, `amdgpu_dm_abm_level`, `amdgpu_damage_clips`, `amdgpu_freesync_vid_mode`, and `amdgpu_dc_visual_confirm`.

Reference-counted DC objects are common. The chunk retains/releases `dc_sink`, `dc_stream_state`, `dc_plane_state`, and `dc_state` objects explicitly, with `DEFINE_FREE` helpers used in a few local scopes. DRM objects use DRM core cleanup paths plus explicit `kfree` for DM-owned wrappers.

## Dependencies

This chunk sits at the boundary of several subsystems:

- AMD Display Core APIs: `dc_create`, `dc_destroy`, `dc_hardware_init`, `dc_resume`, `dc_set_power_state`, `dc_commit_streams`, `dc_state_*`, `dc_stream_*`, `dc_link_*`, `dc_dsc_*`, `dc_validate_*`, `dc_interrupt_set`, `dc_setup_system_context`, and many DC data structures.
- DMUB service APIs: `dmub_srv_*`, `dc_dmub_srv_*`, `dc_stat_get_dmub_notification`, DMUB firmware headers, GPINT command definitions, outbox notification enums, and DMUB trace structures.
- DRM/KMS APIs: atomic helpers, connector/encoder/plane/crtc helpers, MST helpers, DP AUX/CEC helpers, HDMI infoframes, EDID parsing, color/HDR/content/scaling properties, vblank/event helpers, writeback connectors, privacy screen state, and mode validation.
- AMDGPU core APIs: CGS, BO allocation/free, IRQ registration, firmware request/release, PSP firmware table accounting, power management, SMU watermark programming, ATOM BIOS parsing, scratch registers, IP version helpers, reset status, and device flags.
- Local AMDGPU DM modules: `amdgpu_dm_irq`, `amdgpu_dm_plane`, `amdgpu_dm_crtc`, `amdgpu_dm_mst_types`, `amdgpu_dm_hdcp`, `amdgpu_dm_wb`, `amdgpu_dm_psr`, `amdgpu_dm_replay`, `dm_helpers`, color management, FreeSync module, and debugfs support.
- Kernel services: workqueues, completions, spinlocks, mutexes/scoped guards, component framework, backlight, ACPI video, power supply, PCI, firmware loading, and sysfs attributes.

Many APIs called from this range are declared elsewhere in the same file after line 8708 or in neighboring DM source files, including atomic commit/check implementation, connector/encoder initialization, connector mode enumeration, I2C creation, FreeSync reset/cap updates, PSR/Replay helpers, MST fairness calculation, and final connector mode-list augmentation.

## Risks And Edge Cases

- The lifecycle paths are tightly ordered. `amdgpu_dm_init` creates DC before many workqueues and callbacks, while `amdgpu_dm_fini` tears down workqueues, DC callbacks, DMUB notification buffers, DC, CGS, and FreeSync. Any new early-return path must preserve cleanup for partially initialized objects.
- DMUB setup has multiple memory windows and firmware-size offsets. Incorrect `inst_const`, BSS, VBIOS, PSP header, or `fw_inst_size` handling can corrupt the DMUB framebuffer layout or fail PSP/direct firmware load paths.
- `dm_dmub_sw_init` and error paths allocate `dmub_srv`, `dmub_bo`, and `dmub_fb_info` progressively. Some failures return directly and rely on later fini paths; changes here risk leaks or double frees if ownership assumptions are altered.
- HPD handling is concurrent across IRQ context, DMUB outbox work, delayed HDMI debounce work, per-link HPD RX workqueues, DRM polling, and suspend/resume flushing. Correct use of `hpd_lock`, `dc_lock`, spinlocks, and work cancellation is critical.
- HDMI HPD debounce compares cached and redetected sinks to suppress spurious hotplug events. This depends on correct `dc_sink_retain`/`dc_sink_release` handling for `hdmi_prev_sink` and on not racing connector destruction.
- `amdgpu_dm_update_connector_after_detect` mutates `dc_sink`, EDID, CEC, FreeSync caps, backlight caps, panel type, and content-protection state under DRM mode config locking except during poll-worker paths. Sink equality, MST special cases, forced connectors, and EDID management are easy to regress.
- Suspend/resume paths manipulate both DRM atomic state and DC state. `dm_destroy_cached_state` deliberately releases duplicated DC streams/planes so atomic check recreates them. Missing a release or retaining an old stream can leave stale DC state or refcount warnings.
- GPU reset restore assumes `cached_dc_state` still represents the pre-reset stream/plane topology while link encoder assignments are copied from current state. This is sensitive to DC internal assignment semantics.
- Pageflip completion has VRR-specific front-porch behavior. Calling `drm_crtc_accurate_vblank_count` at the wrong time or delivering the event from the wrong IRQ can produce incorrect timestamps or sequence numbers.
- Vblank/vupdate/FreeSync BTR updates differ by ASIC family. The ordering split before and after `AMDGPU_FAMILY_AI` is intentional; moving BTR code can break VRR behavior on pre-DCE12 or newer hardware.
- `dm_allocate_gpu_mem` adds allocations to `da_list`, while `dm_free_gpu_mem` deletes during list iteration. The current code breaks immediately after deletion; future multi-entry cleanup must use safe iteration.
- Backlight conversion mixes user-scale brightness, firmware PWM units, AUX nits/millinits, ACPI defaults, quirk masks, OLED/AUX policy, and custom luminance curves. Division by `max - min` assumes validated ranges.
- Plane format conversion and dirty rectangle generation are strict. Unsupported formats return `-EINVAL`; too many damage clips or rotations force full-frame updates. Incorrect dirty rect indexing can exceed `DC_MAX_DIRTY_RECTS` or under-update PSR SU panels.
- Stream validation recursively toggles `force_yuv422_output` and `force_yuv420_output` for fallback. This state is stored on the connector and must be restored after recursive attempts.
- MST bandwidth state is shared across DRM MST topology state and DM connector state. `pbn`, `vcpi_slots`, DSC enablement, and PBN dividers must stay synchronized with generated DC streams.
- The file uses many compile-time feature guards (`CONFIG_DRM_AMD_SECURE_DISPLAY`, `CONFIG_DRM_AMD_DC_FP`, `CONFIG_DEBUG_FS`, `CONFIG_ACPI`, `AMD_PRIVATE_COLOR`). Behavior and required cleanup differ by build configuration.
- `amdgpu_dm_connector_funcs_force` and `create_eml_sink` assign `aconnector->drm_edid` from new EDID reads without freeing a previous pointer in the visible code path; callers must ensure this path is not repeatedly leaking or overwriting live EDID ownership.
- `amdgpu_dm_get_native_mode` begins in this chunk and the line range stops inside its `list_for_each_entry` block, so conclusions about its final fallback/side effects require the next chunk.

## Unresolved Cross-Chunk References

- The chunk ends before the rest of `amdgpu_dm_get_native_mode` and before helpers that add common fixed-panel modes. The complete connector mode-list construction cannot be described from this range alone.
- The main atomic commit and atomic check implementations are declared near the top but not present in this range: `amdgpu_dm_atomic_setup_commit`, `amdgpu_dm_atomic_commit_tail`, and `amdgpu_dm_atomic_check`.
- Connector and encoder creation helpers are declared but defined later or elsewhere: `amdgpu_dm_connector_init`, `amdgpu_dm_encoder_init`, `amdgpu_dm_connector_get_modes`, `create_i2c`, and `amdgpu_set_panel_orientation`.
- FreeSync state reset and timing comparison are referenced but outside this visible implementation: `reset_freesync_config_for_crtc` and `is_timing_unchanged_for_freesync`.
- Many local module calls are implemented outside this chunk, including CRTC initialization/IRQ helpers, plane scaling/buffer/color helpers, MST topology and DSC fairness helpers, HDCP workqueue helpers, PSR/Replay capability setup, ISM enable/disable, color property creation, and debugfs initialization.
- The report cannot resolve final per-file behavior for stream commitment, plane programming after atomic validation, or connector mode enumeration because those code paths continue beyond line 8708.
