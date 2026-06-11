# Research: sources/bpf-next/net/mac80211/aes_ccm.h

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aes_ccm.h`
- Purpose: inline IEEE 802.11-specific CCM adapter over the generic AEAD helpers.
- Important symbols/config: `CCM_AAD_LEN`, `ieee80211_aes_key_setup_encrypt()`, `ieee80211_aes_ccm_encrypt()`, `ieee80211_aes_ccm_decrypt()`, `ieee80211_aes_key_free()`.
- Dependencies: `aead_api.h`; assumes AAD starts with a big-endian 16-bit length and passes `aad + 2` with `be16_to_cpup((__be16 *)aad)`.
- Integration role: fixes the algorithm string to `"ccm(aes)"` and hides AEAD API details from 802.11 crypto call sites.
- Risks/study notes: `CCM_AAD_LEN` is defined but not used here; correctness depends on callers formatting the AAD buffer with a 2-byte length prefix.
