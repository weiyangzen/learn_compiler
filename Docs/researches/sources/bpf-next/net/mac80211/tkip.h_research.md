# Research: sources/bpf-next/net/mac80211/tkip.h

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/tkip.h`
- Purpose: Small public/internal header exposing TKIP encrypt/decrypt interfaces and decrypt status codes.
- Important symbols: `ieee80211_tkip_encrypt_data()`, `ieee80211_tkip_decrypt_data()`, and the result enum values `TKIP_DECRYPT_OK`, `TKIP_DECRYPT_NO_EXT_IV`, `TKIP_DECRYPT_INVALID_KEYIDX`, `TKIP_DECRYPT_REPLAY`.
- Dependencies: `linux/types.h`, `linux/crypto.h`, and internal `key.h` for `struct ieee80211_key`.
- Integration role: Defines the contract consumed by other mac80211 components needing TKIP payload processing.
- Risks: The API surface is small but low-level: callers must pass correctly positioned payload pointers and lengths, queue index, and output replay-state storage.
- Study notes: This header intentionally does not expose the internal mixing helpers or `tkip_ctx`; the visible contract is packet-oriented, with replay/error outcomes encoded as negative integers.
