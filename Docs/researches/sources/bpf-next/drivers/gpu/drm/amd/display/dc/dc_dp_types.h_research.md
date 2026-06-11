# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dp_types.h

Source group: `group-001388-0f00c2b87912`
Grouped report: `Docs/researches/groups/group-001388-0f00c2b87912_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dp_types.h`
- Purpose: central DisplayPort/eDP/USB4-DP tunneling type catalog for DC; it defines link rates, training patterns, DPCD bitfield mirrors, sink capabilities, tunneling bandwidth data, PSR/Replay capability records, dongle caps, trace structs, and many temporary DPCD register macros.
- Important symbols/config: `enum dc_link_rate`, `struct dc_link_settings`, `struct dc_lane_settings`, `struct dpcd_caps`, `struct dc_lttpr_caps`, `struct dc_dongle_caps`, `struct dpcd_usb4_dp_tunneling_info`, `struct dp_trace`; many `union ... { bits; raw; }` forms map raw DPCD bytes to named fields.
- Dependencies/integration/risk: depends on `os_types.h` and `dc_ddc_types.h`, and is pulled transitively into wider DC type headers; this is effectively an ABI surface between AUX/DPCD parsing and higher link-management code. Risks are heavy compiler bitfield-layout dependence, legacy/duplicate enum encodings (`LINK_RATE_*` vs `DP_TEST_LINK_RATE_*`), and temporary `#ifndef` DPCD defines that can drift from upstream DRM headers.
