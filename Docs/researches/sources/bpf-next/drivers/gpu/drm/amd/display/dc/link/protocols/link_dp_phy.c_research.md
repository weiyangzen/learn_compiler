# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.c`
- Purpose: low-level DP PHY state management: power state DPCD writes, enable/disable output, lane-drive programming, and FEC readiness/enablement.
- Important symbols: `dp_enable_link_phy()` updates `link->cur_link_settings`, calls HWSS enable, then powers up RX; `dp_disable_link_phy()` may power down RX and clears current settings; `dp_set_hw_lane_settings()` pushes drive settings through link-HWSS; `dp_set_fec_ready()` and `dp_set_fec_enable()` coordinate DPCD and encoder-side FEC state.
- Dependencies: DPCD helpers, training helpers, capability/FEC policy, clock manager notification, resource/encoder lookup, and board workarounds in `link->wa_flags`.
- Integration role: this is the narrow point where abstract training decisions become actual hardware output state and corresponding sink-side DPCD state.
- Risks/study notes: power-down is suppressed by several flags (`dp_keep_receiver_powered`, implicit eDP power control skip, disconnected link type); `dp_set_hw_lane_settings()` has special handling for fixed-VS chips and LTTPR offsets.
