# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_debug.c

Source group: `group-001717-07512fac3dca`
Grouped report: `Docs/researches/groups/group-001717-07512fac3dca_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_debug.c`
- Purpose: debugfs reporting and simple compliance-test toggles for DP.
- Important symbols: `msm_dp_debug_show()` dumps link/panel/mode state; `msm_dp_test_data_show()` and `msm_dp_test_type_show()` expose test pattern info when connected; `msm_dp_test_active_write()` toggles `panel->video_test` only when user writes decimal `1`; `msm_dp_debug_init()` registers debugfs files, skipping compliance controls for eDP.
- Dependencies: `CONFIG_DEBUG_FS`, DRM connector/file APIs, DP link/panel state, debugfs/seq_file helpers.
- Integration role: operator-facing inspection hook for current negotiated mode/link state and compliance video-test activation.
- Risks: `msm_dp_debug_init()` accepts a `connector` parameter but does not assign it into `debug->connector` in visible code, which would make reads dereference an uninitialized pointer; the created `dp_test_active` file is mode `0444` despite having a write handler.
- Study notes: this file is the clearest place to inspect runtime link parameters like `v_level`, `p_level`, effective link rate, and compliance request flags.
