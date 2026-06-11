# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/regd.c

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/regd.c`
Purpose: regulatory-domain management for `rtw88`, including country-code lookup, cfg80211 notifier handling, and per-band txpower region selection.

Important symbols/configuration:
- `rtw_reg_map[]`: static alpha2-to-`rtw_regulatory` table mapping countries to 2G/5G txpower regimes.
- `rtw_reg_ww`: worldwide fallback when efuse country is invalid/unknown.
- State handlers: `rtw_regd_mgmt_worldwide`, `rtw_regd_mgmt_programmed`, `rtw_regd_mgmt_setting`.
- Public API: `rtw_regd_init()`, `rtw_regd_hint()`, `rtw_regd_get()`, `rtw_regd_srrc()`, `rtw_regd_has_alt()`.

Dependencies:
- `main.h`/`regd.h` for driver structs and enums.
- cfg80211/mac80211 types: `wiphy`, `regulatory_request`, `regulatory_hint()`, `NL80211_*`.
- PHY hooks: `rtw_phy_adaptivity_set_mode()` and `rtw_phy_set_tx_power_level()`.

Integration role:
- `rtw_regd_init()` is meant before `ieee80211_register_hw()`.
- `rtw_regd_hint()` is meant after registration, triggering cfg80211 with efuse country if programmed.
- Notifier updates driver-local regulatory state and immediately reapplies adaptivity and tx power on the current channel.
- `rtw_regd_get()` is the bridge from current band to per-band txpower region tables elsewhere.

Risks:
- Unknown country codes silently degrade to worldwide.
- State machine only accepts certain initiator/state combinations; other requests are ignored by design.
- `rtw_regd_alt[regd]` assumes valid caller-provided `regd` indexing.
- Hardware capability handling only strips 80 MHz support; no other channel-width downgrades are visible here.

Study notes:
- The driver separates “what cfg80211 asked for” from “what txpower rule table to use”.
- The `REGULATORY_STRICT_REG`/`REGULATORY_COUNTRY_IE_IGNORE` toggling is central to how efuse-programmed countries are enforced vs user overrides.
