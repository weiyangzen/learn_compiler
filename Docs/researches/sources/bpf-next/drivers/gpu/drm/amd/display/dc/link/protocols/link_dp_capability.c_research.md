# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.c

Source group: `group-001435-59ef1317a274`
Grouped report: `Docs/researches/groups/group-001435-59ef1317a274_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.c`
- Purpose: central DP/eDP capability discovery and link-cap decision engine: reads DPCD, interprets dongles/LTTPRs/cables/DSC/FEC/Replay/USB4 tunneling, and computes reported/verified/max link settings.
- Important symbols: `retrieve_link_cap()` is the main capability read path; `detect_dp_sink_caps()`/`detect_edp_sink_caps()` expose it; `dp_get_max_link_cap()`, `link_decide_link_settings()`, `decide_fallback_link_setting()`, and `dp_verify_link_cap_with_retries()` convert raw caps into operational settings.
- Dependencies: heavily coupled to `link_ddc`, `link_dpcd`, `link_dp_dpia`, `link_dp_phy`, `link_dp_training`, IRQ helpers, encoder/resource lookup, DMUB cable-ID queries, and eDP helpers.
- Integration role: populates `link->dpcd_caps`, `reported_link_cap`, `verified_link_cap`, `wa_flags`, and dongle/cable/tunnel state that downstream training, FEC enablement, IRQ handling, and mode validation consume.
- Configuration/workarounds: many policy gates live off `link->dc->debug` and chip caps, including LTTPR mode behavior, UHBR disabling, TBT3 USB4 quirk handling, fixed-VS retimer assumptions, and MacBook sink quirks.
- Risks/study notes: this file mixes raw capability reads with policy overrides and board-specific quirks, so “capability” here is not purely sink-reported; fallback search skips some obscure rates intentionally; USB4/DPIA bandwidth allocation can override LTTPR-derived max lane/rate.
