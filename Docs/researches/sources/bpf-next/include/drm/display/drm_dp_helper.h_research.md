# Research: sources/bpf-next/include/drm/display/drm_dp_helper.h

Source group: `group-003715-d7326e44f6c5`
Grouped report: `Docs/researches/groups/group-003715-d7326e44f6c5_research.md`

## `sources/bpf-next/include/drm/display/drm_dp_helper.h`
- Purpose: main helper API for DisplayPort link training, DPCD/AUX access, downstream capability parsing, backlight, CEC-over-AUX, PCON, bandwidth math, and generic DP utility logic.
- Important symbols: `drm_dp_aux` is the core runtime object, with transport callback, optional `wait_hpd_asserted`, DDC adapter, counters, CEC state, and remote/power/probe flags. The header exposes many small capability inline helpers, DPCD read/write convenience wrappers, LTTPR/FEC/DSC helpers, backlight helpers, and PCON/CRC/bandwidth APIs. `drm_dp_vsc_sdp` and `drm_dp_as_sdp` describe higher-level SDP metadata.
- Dependencies/integration: builds directly on `drm_dp.h`; ties together DRM connectors, CRTCs, panels, I2C-over-AUX, CEC, and EDID handling. `drm_dp_aux_register()` exposes a DDC adapter to the rest of DRM.
- Risks: `transfer()` has strict semantics: only `reply` may be modified, partial transfers become `-EPROTO`, and callbacks may be invoked even when device/panel power state is inconvenient. The byte-by-byte fallback in `drm_dp_dpcd_read_data()` is a compatibility workaround that can hide marginal hardware behavior and increase latency. Many features are Kconfig-gated with stubbed success/no-op fallbacks.
- Study notes: understand three layers separately: AUX transport contract, capability parsing/link training helpers, and optional feature stacks (backlight, CEC, PCON, CRC). The inline helpers document expected DPCD interpretation very clearly.
