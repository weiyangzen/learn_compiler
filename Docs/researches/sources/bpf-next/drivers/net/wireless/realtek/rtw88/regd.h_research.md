# Research: sources/bpf-next/drivers/net/wireless/realtek/rtw88/regd.h

Source group: `group-002883-0042ab772b99`
Grouped report: `Docs/researches/groups/group-002883-0042ab772b99_research.md`

## `sources/bpf-next/drivers/net/wireless/realtek/rtw88/regd.h`
Purpose: public declarations for regulatory support and legacy channel-plan constants.

Important symbols/configuration:
- `enum rtw_chplan_id`: Realtek-specific channel-plan IDs.
- `enum country_code_type`: older country code categories.
- Compatibility aliases:
  - `IEEE80211_CHAN_NO_IBSS`
  - `IEEE80211_CHAN_PASSIVE_SCAN`
  both mapped to `IEEE80211_CHAN_NO_IR`.
- Declares `rtw_regd_*` APIs.

Dependencies:
- Needs `struct rtw_dev` from other headers.
- Uses kernel wireless flag macros.

Integration role:
- Thin interface layer used by the rest of `rtw88` to initialize and query regulatory handling.

Risks:
- Mostly declarative; the main risk is historical enum values drifting from firmware/efuse expectations.
- Alias macros preserve older semantics but can obscure the fact that cfg80211 now uses `NO_IR`.

Study notes:
- This header is small; the operational behavior is all in `regd.c`.
