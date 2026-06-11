# Research: sources/bpf-next/net/mac80211/wep.c

Source group: `group-004098-ad649fb99c1d`
Grouped report: `Docs/researches/groups/group-004098-ad649fb99c1d_research.md`

## `sources/bpf-next/net/mac80211/wep.c`
- Purpose: software WEP encrypt/decrypt path for mac80211 TX/RX, including IV handling and CRC/ICV processing.
- Important symbols: `ieee80211_wep_init()` seeds IV; `ieee80211_wep_weak_iv()` and `ieee80211_wep_get_iv()` avoid known RC4 weak IV patterns; `ieee80211_wep_add_iv()`/`ieee80211_wep_remove_iv()` manipulate skb layout; `ieee80211_wep_encrypt_data()`/`ieee80211_wep_decrypt_data()` do RC4 plus CRC32 ICV; `ieee80211_crypto_wep_encrypt()`/`ieee80211_crypto_wep_decrypt()` integrate with mac80211 handler chains.
- Dependencies: `wep.h`, `ieee80211_i.h`, skb helpers, CRC32, ARC4 context, TX/RX status flags and key state.
- Integration role: used when hardware does not fully offload WEP or only requests IV space generation. It also supports protected shared-key authentication frames, as seen from util.c.
- Risks: WEP is inherently insecure; this code only implements compatibility. skb headroom/tailroom assumptions are strict, and the receive path must correctly honor driver flags like `RX_FLAG_DECRYPTED`, `IV_STRIPPED`, and `ICV_STRIPPED` to avoid double-processing or malformed frames.
- Study notes: focus on the layout transformation around header/IV/ICV, then on the hardware-offload branches. The “weak IV skip” logic is the only protocol-specific mitigation beyond basic WEP framing.
