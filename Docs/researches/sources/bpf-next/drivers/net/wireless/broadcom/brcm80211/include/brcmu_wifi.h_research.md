# Research: sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_wifi.h

Source group: `group-002792-1029c28e70b9`
Grouped report: `Docs/researches/groups/group-002792-1029c28e70b9_research.md`

## `sources/bpf-next/drivers/net/wireless/broadcom/brcm80211/include/brcmu_wifi.h`
- Purpose: common wireless constants for channels, bands, rates, chanspec helpers, bandwidth capability flags, security/auth bitmaps, and selected 802.11 limits.
- Key symbols: channel spacing constants, `WL_CHANSPEC_*` masks, `CHSPEC_*` query macros, inline helpers like `lower_20_sb()`, `ch20mhz_chspec()`, legacy rate values (`BRCM_RATE_*`), `MCSSET_LEN`, crypto/auth constants, and HT RX STBC capability values.
- Dependencies/integration: this is a foundational shared header used by both Broadcom utility code and brcmsmac driver logic.
- Risks/study notes: it mixes low-level on-wire/channel encoding with policy-style capability bits, so it has very broad blast radius; several macros assume 16-bit legacy chanspec format rather than newer generalized representations.
