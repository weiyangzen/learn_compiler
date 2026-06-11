# Research: sources/bpf-next/drivers/net/wireless/ath/key.c

Source group: `group-002766-e54f15e7ce2a`
Grouped report: `Docs/researches/groups/group-002766-e54f15e7ce2a_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/key.c`
- Purpose: Shared ATH key-cache management and cipher programming.
- Important symbols: `ath_hw_keyreset()`, `ath_hw_keysetmac()`, `ath_hw_set_keycache_entry()`, `ath_setkey_tkip()`, `ath_key_config()`, `ath_key_delete()`.
- Dependencies/config: `reg.h` register layout, mac80211 key/cipher constants, `common->crypt_caps` feature flags, optional write-buffer hooks in ops.
- Integration role: Converts mac80211 key requests into hardware key-cache entries, including TKIP’s multi-entry MIC handling.
- Risks: Key-cache programming order is hardware-critical, especially TKIP where inverted key words are written first to avoid transient MIC faults. Slot allocation reserves ranges for TKIP split/combined MIC layouts and can return `-ENOSPC`. Delete intentionally leaves some keys programmed to avoid breaking queued TX.
- Study notes: Pairwise/group/AP/IBSS handling differs mainly in MAC address association and slot reservation policy.
