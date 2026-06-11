# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_panel.c

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_panel.c`
- Purpose: sink capability discovery, EDID handling, panel timing programming, VSC SDP handling for YUV420, PSR capability reads, and internal test-pattern generation.
- Important symbols/configuration: `msm_dp_panel_private` ties AUX/link/MMIO together; `msm_dp_panel_read_dpcd()` negotiates link rate/lane count with DT and LTTPR limits, including eDP 1.4 `SUPPORTED_LINK_RATES`; `msm_dp_panel_timing_cfg()` programs link/interface timing registers and optionally enables VSC SDP for YUV420.
- Dependencies/integration: depends on AUX and link state from `dp_link.c`, register definitions from `dp_reg.h`, SDP packing helpers from `dp_utils.c`, and DRM EDID/DDC helpers. `dp_display.c` uses it for sink-cap reads, mode-bpp selection, and sink-test handling.
- Risks: EDID failure is partially tolerated and reinterpreted as disconnect if AUX reports link loss; link-rate negotiation mixes sink caps, DT ceilings, and LTTPR ceilings, so debugging mode-limit issues requires checking all three sources. Timing and SDP programming are raw register writes, so hardware-version differences matter.
- Study notes: follow `read_sink_caps -> init_panel_info -> timing_cfg` for normal setup. The YUV420 path is notable because it couples bridge mode-set decisions to SDP generation and `MMSS_DP_INTF_CONFIG` wide-bus programming.
