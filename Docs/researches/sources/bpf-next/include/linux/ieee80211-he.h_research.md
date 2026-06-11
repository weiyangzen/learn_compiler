# Research: sources/bpf-next/include/linux/ieee80211-he.h

Source group: `group-003763-48fbf606ec7d`
Grouped report: `Docs/researches/groups/group-003763-48fbf606ec7d_research.md`

## `sources/bpf-next/include/linux/ieee80211-he.h`
- Purpose: 802.11ax HE definitions for TWT, HE capability/operation elements, spatial reuse, MU EDCA, 6 GHz operation, TPE, and related size helpers.
- Important symbols/config: `struct ieee80211_he_cap_elem`, `ieee80211_he_mcs_nss_supp`, `ieee80211_he_operation`, `ieee80211_he_6ghz_oper`, `ieee80211_tx_pwr_env`; dense HE MAC/PHY capability masks; inline size/validation helpers for HE caps, PPE thresholds, HE operation, HE SPR, and TPE.
- Dependencies: `linux/types.h`, `if_ether.h`, and common bit/unaligned helpers from the wider kernel environment; some enums/macros reuse HT/VHT concepts.
- Integration role: core Wi-Fi stack code relies on these fixed layouts and helper routines when parsing/constructing HE information elements and deriving supported bandwidth/MCS/TPE semantics.
- Risks: several helpers assume minimum caller-side validation or include element-extension-ID length in a non-obvious way (`ieee80211_he_oper_size()`, `ieee80211_he_spr_size()` add one byte for ext ID). Incorrect interpretation of capability bits can mis-size variable fields.
- Study notes: compare this with EHT: HE helpers establish the earlier pattern for capability-length derivation and optional-field walking, especially around PPE thresholds and 6 GHz operation extraction.
