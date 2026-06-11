# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.c

Source group: `group-002787-0e3b3e12c0be`
Grouped report: `Docs/researches/groups/group-002787-0e3b3e12c0be_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/brcmsmac/channel.c`
- Purpose: channel/regulatory manager for `brcmsmac`, mapping SROM/world regulatory info into cfg80211 regdomains and per-rate transmit power limits, plus chanspec validation and application.
- Important symbols/config: `brcms_regdom_x2` and `cntry_locales` encode the visible built-in regulatory data; `brcms_c_channel_mgr_attach()` derives default/world regdomain from SPROM `alpha2`; `brcms_c_channel_reg_limits()` fills `struct txpwr_limits`; `brcms_reg_notifier()` applies cfg80211 regulatory changes and radio-disable logic.
- Dependencies/integration: depends on cfg80211/mac80211/regulatory APIs, PHY channel validity helpers, chanspec macros, STF/gmode/nmode setters, and low MAC `brcms_b_set_chanspec`.
- Risks: visible country table is extremely small in this subset, so most behavior falls back to `"X2"`; tx-power code uses many implicit conventions such as quarter-dBm encoding and “0 means copy from fallback value”; regulatory flags directly affect radio enablement.
- Study notes: read in layers: regulatory database, tx-power synthesis, chanspec validation, and notifier behavior; the local constraint clamp helper is straightforward and reused before applying a channel.
