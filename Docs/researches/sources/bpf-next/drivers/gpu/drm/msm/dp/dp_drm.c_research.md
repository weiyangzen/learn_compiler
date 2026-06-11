# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_drm.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_drm.c`
- Purpose: DRM bridge/connector glue for MSM DP and eDP.
- Important symbols/configuration: `msm_dp_bridge_ops` implements detect, mode enumeration, atomic check/enable/disable, HPD hooks, debugfs, and DP-audio callbacks; `msm_edp_bridge_ops` specializes eDP for PSR/self-refresh and omits physical-detect/HPD/mode-probe assumptions; `msm_dp_bridge_init()` sets bridge ops/flags and optionally attaches a downstream bridge.
- Dependencies/integration: sits between generic DRM and `dp_display.c`; calls `msm_dp_display_get_modes`, `msm_dp_display_set_psr`, `msm_dp_bridge_*` helpers, and uses `drm_bridge_connector_init()` for connector creation.
- Risks: DP atomic check rejects disable/reconfigure attempts after unplug by returning `-ENOTCONN`, explicitly working around DRM pipeline state mismatches. eDP PSR paths depend on correct old/new CRTC self-refresh state transitions.
- Study notes: compare DP vs eDP bridge op sets; the split explains why eDP mode validation is permissive and why HPD/detect are only enabled for pluggable DP.
