# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/cmn_defs.h

Source group: `group-002738-15c2b21ce464`
Grouped report: `Docs/researches/groups/group-002738-15c2b21ce464_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/cmn_defs.h`
- Purpose: small common sizing constants for radios/devices/links.
- Important symbols/config:
  - `MAX_RADIOS`, `ATH12K_MAX_DEVICES`, `ATH12K_GROUP_MAX_RADIO`.
  - `ATH12K_SCAN_MAX_LINKS`, `ATH12K_NUM_MAX_LINKS`.
  - `MAX_MU_GROUP_ID`.
- Dependencies: `IEEE80211_MLD_MAX_NUM_LINKS` from mac80211.
- Integration role: feeds array dimensions and group/link accounting used broadly in `core.h` and related code.
- Risks: these are compile-time topology limits; changing them affects many structure layouts.
- Study notes: `ATH12K_NUM_MAX_LINKS` intentionally adds extra scan links beyond MLD link count.
