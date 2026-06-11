# Research: sources/bpf-next/net/mac80211/aes_gcm.h

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aes_gcm.h`
- Purpose: inline IEEE 802.11 GCMP adapter over the generic AEAD helpers.
- Important symbols/config: `GCM_AAD_LEN`, `ieee80211_aes_gcm_encrypt()`, `ieee80211_aes_gcm_decrypt()`, `ieee80211_aes_gcm_key_setup_encrypt()`, `ieee80211_aes_gcm_key_free()`.
- Dependencies: `aead_api.h`, big-endian AAD length prefix convention, `IEEE80211_GCMP_MIC_LEN`.
- Integration role: pins the algorithm to `"gcm(aes)"` and standardizes GCMP MIC size and AAD extraction.
- Risks/study notes: like CCM, caller-visible AAD packing is critical and not enforced by types.
