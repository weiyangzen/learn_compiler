# Research: sources/bpf-next/net/mac80211/key.h

Source group: `group-004091-9f515c90574b`
Grouped report: `Docs/researches/groups/group-004091-9f515c90574b_research.md`

## `sources/bpf-next/net/mac80211/key.h`
- Purpose: internal key API and data layout shared across mac80211 key users.
- Important symbols: `NUM_DEFAULT_KEYS`, `NUM_DEFAULT_MGMT_KEYS`, `NUM_DEFAULT_BEACON_KEYS`, and `INVALID_PTK_KEYIDX`; `enum ieee80211_internal_key_flags` (`KEY_FLAG_UPLOADED_TO_HARDWARE`, `KEY_FLAG_TAINTED`); TKIP helper structs; the main `struct ieee80211_key`, which embeds cipher-specific replay/PN state plus variable-length `struct ieee80211_key_conf conf` at the end.
- Dependencies/integration: includes kernel crypto types and `net/mac80211.h`; exported prototypes match the implementation in `key.c` and are consumed by interface, link, station, and driver-facing code.
- Risks: `struct ieee80211_key_conf` must stay last because it contains variable key material; callers must treat the object as dynamically sized. The union mixes per-cipher state with different semantics, so code must switch on `conf.cipher` before accessing fields.
- Study notes: this header is the quickest way to understand which key slots exist and what runtime state is preserved per cipher, especially replay counters and RX PN arrays.
