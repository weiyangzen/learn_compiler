# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_display.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_display.c`
- Purpose: top-level Qualcomm MSM DisplayPort/eDP platform driver; owns probe/remove, runtime PM, IRQ handling, HPD event sequencing, bridge callbacks, and wiring of AUX/link/panel/ctrl/audio submodules into DRM.
- Important symbols/configuration: `psr_enabled` module param gates PSR on capable sinks; `msm_dp_display_private` is the central state object; `msm_dp_desc_*` tables map DT compatibles and MMIO base addresses to controller IDs and `wide_bus_supported`; HPD/event state machines use `ST_*` and `EV_*` enums plus an 8-entry ring buffer.
- Dependencies/integration: binds into MSM KMS via `component_add()` and `priv->kms->dp[id]`; relies on `msm_dp_aux_*`, `msm_dp_link_*`, `msm_dp_panel_*`, `msm_dp_ctrl_*`, `msm_dp_audio_*`, DRM bridge/connector helpers, DP AUX bus population for eDP, and runtime PM/PHY APIs.
- Risks: HPD handling is highly stateful and split across IRQ context, a kthread, DRM atomic bridge hooks, and runtime PM; correctness depends on `event_mutex`, `event_lock`, `link_ready`, and `hpd_state` staying consistent. Several paths defer work by requeueing events with small delays, so ordering bugs are possible during fast plug/unplug or branch-device sink count changes.
- Study notes: trace the normal external DP flow as `probe -> bind -> hpd_enable -> IRQ -> event thread -> process_hpd_high -> bridge atomic enable`; for eDP, compare the always-present panel path where probe populates AUX bus and atomic enable/disable calls plug/unplug handlers directly. Mode validation also cross-links YUV420 and wide-bus behavior.
