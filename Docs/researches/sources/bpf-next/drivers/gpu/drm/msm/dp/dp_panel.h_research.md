# Research: sources/bpf-next/drivers/gpu/drm/msm/dp/dp_panel.h

Source group: `group-001718-79ed29217c9c`
Grouped report: `Docs/researches/groups/group-001718-79ed29217c9c_research.md`

## `sources/bpf-next/drivers/gpu/drm/msm/dp/dp_panel.h`
- Purpose: shared panel-facing types and exported APIs.
- Important symbols/configuration: `struct msm_dp_display_mode` carries the adjusted DRM mode plus derived polarity flags, bpp, and YUV420 selection; `struct msm_dp_panel` stores raw DPCD, downstream-port info, negotiated link info, EDID, PSR caps, test flags, VSC-SDP support, and hardware revision.
- Dependencies/integration: includes AUX/link types and exposes timing, sink-cap, mode, TPG, VSC-SDP, and teardown helpers used by display/ctrl code.
- Risks: `is_link_rate_valid()` and `is_lane_count_valid()` only whitelist common DP bandwidth codes and lane counts; new link modes would require explicit extension here.
- Study notes: this header is the contract between sink-cap parsing and controller programming; `msm_dp_panel` is the layer where abstract mode info becomes DP-specific link constraints.
