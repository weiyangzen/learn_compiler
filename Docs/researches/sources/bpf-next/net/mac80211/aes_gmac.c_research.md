# Research: sources/bpf-next/net/mac80211/aes_gmac.c

Source group: `group-004088-2efe4388cd35`
Grouped report: `Docs/researches/groups/group-004088-2efe4388cd35_research.md`

## `sources/bpf-next/net/mac80211/aes_gmac.c`
- Purpose: computes AES-GMAC MICs for BIP-GMAC-128/256 management protection.
- Important symbols/config: `ieee80211_aes_gmac()`, `ieee80211_aes_gmac_key_setup()`, `ieee80211_aes_gmac_key_free()`, `GMAC_AAD_LEN`, `GMAC_NONCE_LEN`.
- Dependencies: AEAD GCM implementation, `scatterlist`, AES block sizing, beacon detection, `IEEE80211_GMAC_MIC_LEN`.
- Integration role: builds a synthetic GCM authentication request with AAD + payload + zeroed MIC region, derives IV as `nonce || 0...01`, and reuses `crypto_aead_encrypt()` to produce GMAC.
- Risks/study notes: returns `-EINVAL` for frames shorter than MIC length; beacon path assumes an 8-byte timestamp to mask; auth length is encoded as `GMAC_AAD_LEN + data_len`, so callers must supply `data_len` including MIC trailer semantics expected here.
