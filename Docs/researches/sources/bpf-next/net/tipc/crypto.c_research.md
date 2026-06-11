# Research: sources/bpf-next/net/tipc/crypto.c

Source group: `group-004149-c024881aa93f`
Grouped report: `Docs/researches/groups/group-004149-c024881aa93f_research.md`

## `sources/bpf-next/net/tipc/crypto.c`
- Purpose: full TIPC crypto engine for key validation/generation, AEAD setup, encrypt/decrypt, encrypted header handling, key distribution, rekey scheduling, and TX/RX key state transitions.
- Important symbols/config: `sysctl_tipc_max_tfms`, `sysctl_tipc_key_exchange_enabled`; key slots `KEY_MASTER/KEY_1..KEY_3`; timers `TIPC_TX_*` and `TIPC_RX_*`; core structs `tipc_key`, `tipc_tfm`, `tipc_aead`, `tipc_crypto`; only `"gcm(aes)"` is accepted in `tipc_aead_key_validate()`.
- Dependencies/integration: Linux crypto AEAD API, RNG, RCU/refcount/per-cpu state, `sk_buff` SG mapping, bearer send path, node lookup, TIPC workqueues, and `tipc_rcv()`/`tipc_crypto_msg_rcv()`; `tipc_crypto_xmit()` and `tipc_crypto_rcv()` are the main integration points for packet path code.
- Risks: concurrency is intricate across RCU, spinlocks, atomics, async crypto callbacks, and delayed work; sequence-number wrap triggers key revocation; negative/zero `users` counts are overloaded as lifecycle signals; TX can decrypt via cloned cluster keys, so ownership/refcount mistakes here would be severe.
- Study notes: `tipc_ehdr_build()` chooses cluster-wide vs per-peer sequence space; RX can realign unknown key slots with `tipc_crypto_key_try_align()`; key exchange is carried in `MSG_CRYPTO/KEY_DISTR_MSG`; TX rekeying clones current key material, regenerates bytes, attaches as pending, then distributes.
