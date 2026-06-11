# Research: sources/bpf-next/net/mac80211/wpa.c

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/wpa.c`
- Purpose: software cryptographic framing for TKIP, CCMP, GCMP, BIP-CMAC, and BIP-GMAC, plus Michael MIC handling.
- Important symbols: `ieee80211_tx_h_michael_mic_add()` / `ieee80211_rx_h_michael_mic_verify()` for TKIP MIC handling; `ieee80211_crypto_tkip_encrypt()` / `_decrypt()`; `ieee80211_crypto_ccmp_encrypt()` / `_decrypt()` with `ccmp_special_blocks()` and PN helpers; `ieee80211_crypto_gcmp_encrypt()` / `_decrypt()` with analogous GCM helpers; `ieee80211_crypto_aes_cmac_encrypt()` / `_decrypt()` and `ieee80211_crypto_aes_gmac_encrypt()` / `_decrypt()` for management frame protection.
- Dependencies: `tkip.h`, `aes_ccm.h`, `aes_gcm.h`, `aes_cmac.h`, `aes_gmac.h`, kernel crypto APIs, `ieee80211_i.h`, RX/TX status flags, per-key replay counters/PN state.
- Integration role: core software fallback and partial-offload support for WPA-era ciphers. It manages IV/MMIE insertion, PN increment/replay protection, MIC verification, and protected-frame header rewriting around driver offload capabilities.
- Risks: this file is security-critical. Correct use of `RX_FLAG_*`/`KEY_FLAG_*` offload flags, PN comparison, AAD construction, and skb layout transforms is essential. Some paths allocate memory in RX (`kmalloc` for GMAC MIC buffer), so failure handling matters under pressure.
- Study notes: organize by cipher family rather than file order. The recurring pattern is: reserve header/tail space, populate IV/PN/MMIE, optionally do software crypto, then strip/validate on RX. Compare CCMP and GCMP side-by-side to see the shared framing model.
