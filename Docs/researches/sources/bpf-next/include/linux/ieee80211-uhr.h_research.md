# Research: sources/bpf-next/include/linux/ieee80211-uhr.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/ieee80211-uhr.h`
- Purpose: early 802.11bn/UHR definitions for UHR operation/capability elements, including DPS, NPCA, P-EDCA, DBE, and SMD info.
- Important symbols/config: `struct ieee80211_uhr_operation`, `ieee80211_uhr_npca_info`, `ieee80211_uhr_dps_info`, `ieee80211_uhr_dbe_info`, `ieee80211_uhr_p_edca_info`, `ieee80211_uhr_cap`, `ieee80211_uhr_cap_phy`; large MAC capability masks and validators/accessors like `ieee80211_uhr_oper_size_ok()`, `ieee80211_uhr_npca_info()`, `ieee80211_uhr_capa_size_ok()`.
- Dependencies: `types.h`, `if_ether.h`, unaligned/endian-safe comparisons via `cpu_to_le16/32`; semantics closely parallel HE/EHT variable-IE parsing patterns.
- Integration role: this is the parser/build contract for experimental or emerging UHR support; helpers encode optional-field layout decisions based on enable bits.
- Risks: many fields are draft-spec based (`P802.11bn_D1.3` comments), so layout churn is a real maintenance risk. Accessors explicitly forbid beacon-form usage for some paths; callers must respect `beacon` vs. non-beacon structure rules.
- Study notes: compare the size-walking logic with EHT; NPCA/DBE optional disabled-subchannel bitmaps are the key variable-length branches. Draft-status comments make this header especially sensitive to spec updates.
