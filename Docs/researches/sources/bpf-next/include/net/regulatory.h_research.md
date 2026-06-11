# Research: sources/bpf-next/include/net/regulatory.h

Source group: `group-003838-6a3314740f0e`
Grouped report: `Docs/researches/groups/group-003838-6a3314740f0e_research.md`

## `sources/bpf-next/include/net/regulatory.h`
- Purpose: cfg80211 regulatory-domain data structures, request tracking, device regulatory flags, and convenient rule-construction macros.
- Important symbols: `struct regulatory_request`, `enum ieee80211_regulatory_flags`, `struct ieee80211_reg_rule`, `struct ieee80211_regdomain`, `REG_RULE`/`REG_RULE_EXT`.
- Dependencies: 802.11/nl80211 types, RCU, list handling.
- Integration role: shared internal representation for regulatory requests from core/user/driver/country-IE sources and the resulting per-band/channel rules.
- Risks/study notes: flag interactions are strict, especially `REGULATORY_WIPHY_SELF_MANAGED`; alpha2 special codes (`00/99/98/97`) are semantic control values, not ordinary countries.
