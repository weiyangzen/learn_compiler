# Research: sources/bpf-next/drivers/net/wireguard/noise.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/noise.c`
Purpose: Noise_IKpsk2 handshake and session-key state machine implementation. Important symbols: handshake init constants, `wg_noise_*` APIs, keypair lifecycle, HKDF/HMAC helpers, DH mixing, initiation/response consume/create paths, `wg_noise_handshake_begin_session`.
Dependencies/integration: central crypto engine used by send/receive, peers, device teardown, and timers; depends on index/pubkey lookup tables and protocol constants from `messages.h`. Risks/study notes: lock discipline is strict (`static_identity.lock`, `handshake.lock`, keypair spinlock, RCU); sensitive stack/state is explicitly zeroed; session transitions depend on precise state values and index-hashtable replacement.
