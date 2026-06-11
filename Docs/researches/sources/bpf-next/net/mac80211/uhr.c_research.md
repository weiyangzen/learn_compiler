# Research: sources/bpf-next/net/mac80211/uhr.c

Source group: `group-004097-7ec56bab036d`
Grouped report: `Docs/researches/groups/group-004097-7ec56bab036d_research.md`

## `sources/bpf-next/net/mac80211/uhr.c`

- Purpose: minimal UHR capability translation helper from received IE format into per-station capability state.
- Important symbols/configuration:
  - Sole function: `ieee80211_uhr_cap_ie_to_sta_uhr_cap()`.
  - Inputs: vif context (`sdata`), band capabilities (`sband`), parsed IE pointer/length (`uhr_cap`, `uhr_cap_len`), destination link STA (`link_sta`).
  - It clears `link_sta->pub->uhr_cap`, rejects unsupported vif/band combinations via `ieee80211_get_uhr_iftype_cap_vif()`, marks `has_uhr = true`, copies MAC capability bits directly, and selects PHY capability data through `ieee80211_uhr_phy_cap(uhr_cap, from_ap)` where `from_ap` depends on station-mode vs AP-origin interpretation.
- Dependencies/integration role:
  - Depends on internal declarations from `ieee80211_i.h` plus helpers for UHR capability lookup/parsing.
  - Acts as a narrow parser/adapter in station capability population, likely during association/peer capability processing; it writes into the public station capability struct used elsewhere in mac80211.
- Risks:
  - `uhr_cap_len` is currently unused in the visible code, so bounds/format validation must occur earlier; otherwise this helper assumes `uhr_cap` is already structurally valid.
  - The `from_ap` switch changes PHY capability extraction semantics; wrong vif-type assumptions would populate the wrong half/view of the IE.
- Study notes:
  - This file is intentionally tiny and not self-validating. To understand correctness, the next files to inspect would be the UHR IE parser/definitions and all callers that guarantee `uhr_cap` length and layout before this translation step.
