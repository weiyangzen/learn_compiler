# Research: sources/bpf-next/net/mac80211/tkip.c

Source group: `group-004096-0a8cff121c31`
Grouped report: `Docs/researches/groups/group-004096-0a8cff121c31_research.md`

## `sources/bpf-next/net/mac80211/tkip.c`
- Purpose: TKIP key-mixing, IV formatting, encryption/decryption glue, and exported helpers for phase-1/phase-2 key material generation in mac80211.
- Important symbols: `tkip_sbox[256]` and `tkipS()` implement the TKIP/AES-derived substitution step. `tkip_mixing_phase1()` computes cached 80-bit `P1K`; `tkip_mixing_phase2()` expands to the per-packet RC4 key. Public entry points include `ieee80211_tkip_add_iv()`, `ieee80211_get_tkip_p1k_iv()`, `ieee80211_get_tkip_rx_p1k()`, `ieee80211_get_tkip_p2k()`, `ieee80211_tkip_encrypt_data()`, and `ieee80211_tkip_decrypt_data()`.
- Configuration/state: `PHASE1_LOOP_COUNT` is fixed at 8. TX-side caching lives in `key->u.tkip.tx` and is protected by `txlock`; RX replay and phase-1 state are per queue in `key->u.tkip.rx[queue]`. IV encoding uses TKIP’s split `iv16`/`iv32` layout and extended IV bit.
- Dependencies: Internal key and driver layers via `driver-ops.h`, `key.h`, `wep.h`, and `tkip.h`; Linux helpers for endian/unaligned access; ARC4/WEP routines for the actual stream cipher operation.
- Integration role: This is the implementation behind TKIP software crypto paths and hardware-assist coordination, including `drv_update_tkip_key()` when a driver can upload phase-1 results.
- Risks: Security-sensitive legacy code with concurrency and replay-state subtleties. Correctness depends on lock discipline, skb layout assumptions in `ieee80211_get_tkip_p2k()`, and correct handling of the `only_iv` fast path and hardware-uploaded phase-1 state transitions.
- Study notes: The code is structured around the spec’s two-phase mixing split. The most important behavior detail is that TX caches `P1K` by `iv32`, while RX rejects replay before decryption and may notify hardware with freshly computed `P1K` when needed.
