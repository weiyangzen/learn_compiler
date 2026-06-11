# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_debugfs.c

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_debugfs.c`
- Purpose: implements most AMD display-manager `debugfs` surface for connectors, CRTCs, and card-level DM state. It exposes read/write hooks for DP link training, PHY settings, DSC/PSR/Replay state, HDCP capability, DMUB trace/fw state, IPS metrics, MST topology/status, backlight, hotplug triggering, and secure-display CRC controls.
- Important symbols:
  - `parse_write_buffer_into_params()` is the common hex-oriented parser for many write handlers; it uses `copy_from_user`, tokenizes on spaces/newlines, and converts with `kstrtol(..., 16, ...)`.
  - Large families of handlers exist for DP link/PHY/test-pattern control (`dp_link_settings_*`, `dp_phy_settings_*`, `dp_phy_test_pattern_debugfs_write`), DSC inspection/forcing (`dp_dsc_*`), MST status and force-link changes, Replay/PSR capability/state, and DMUB/IPS telemetry.
  - `connector_debugfs_init()`, `crtc_debugfs_init()`, and `dtn_debugfs_init()` register the file trees and are the primary integration entry points.
- Dependencies:
  - Heavy use of DRM core/debugfs/seqfile APIs, DP MST helpers, and DM/DC internals such as `dc_link_set_preferred_training_settings`, `dc_link_dp_set_test_pattern`, `dc_dmub_trace_event_control`, `dc_dmub_srv_ips_*`, `dc_link_get_psr_state`, `dc_link_get_replay_state`, and DSC timing-generator callbacks.
  - Relies on `amdgpu_dm_connector`, `dm_crtc_state`, `pipe_ctx`, `dc_link`, `dc`, `dmub_srv`, and optional `CONFIG_DRM_AMD_SECURE_DISPLAY` / `CONFIG_DRM_AMD_SECURE_DISPLAY`-gated PSR CRC logic.
- Integration role: this file is the operational/debug control plane for DM. It lets developers override runtime policy, inspect current hardware-programmed state, and trigger re-detection/retraining paths without changing normal userspace APIs.
- Risks:
  - Many handlers walk `current_state->res_ctx.pipe_ctx[]` and then dereference `pipe_ctx` after a `for` loop without proving a match was found; if no matching pipe exists, later dereferences are fragile.
  - Several reads/writes use ad hoc buffer sizes and manual `put_user` loops; truncation and formatting mistakes are possible.
  - Debugfs writes can force hardware state transitions, HPD disablement, retraining, MST re-probes, or property changes with limited validation; concurrency is partly managed by `dc_lock`, `mode_config.mutex`, `crtc->mutex`, and `hpd_lock`, but ordering is subtle.
  - `debugfs_create_file_unsafe()` is used for multiple nodes, so callers rely on external locking/lifetime guarantees.
- Study notes:
  - The DP/DSC paths show how DM maps debugfs inputs to `dc_link_settings`, `link_training_settings`, and connector-side `dsc_settings`.
  - The DMUB trace buffer code documents the firmware ring-buffer layout (`dmub_debugfs_trace_header` / `entry`) and how DM derives chronological output.
  - The secure-display CRC window controls in `crtc_debugfs_init()` show how per-CRTC debugfs mutates `amdgpu_crtc->dm_irq_params`.
