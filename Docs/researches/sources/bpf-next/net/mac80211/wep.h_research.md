# Research: sources/bpf-next/net/mac80211/wep.h

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/wep.h`
- Purpose: declares the software WEP helpers used by mac80211 TX/RX and by callers that need raw WEP data transforms.
- Important symbols: public entry points `ieee80211_wep_init()`, `ieee80211_wep_encrypt_data()`, `ieee80211_wep_encrypt()`, `ieee80211_wep_decrypt_data()`, `ieee80211_crypto_wep_decrypt()`, `ieee80211_crypto_wep_encrypt()`.
- Dependencies: `ieee80211_i.h`, `key.h`, `skbuff` and kernel types; exposes `arc4_ctx`-based APIs.
- Integration role: thin interface between the WEP implementation and the rest of mac80211, especially TX/RX handler chains and authentication management code.
- Risks: no decryption wrapper for arbitrary skb is exported here, only the RX handler; callers should use the right entry point for data vs skb paths.
- Study notes: the header shows the intended boundary: raw RC4/ICV primitives plus full handler-chain hooks.
