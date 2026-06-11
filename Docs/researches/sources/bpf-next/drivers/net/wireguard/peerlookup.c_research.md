# Research: sources/bpf-next/drivers/net/wireguard/peerlookup.c

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/peerlookup.c`
Purpose: peer lookup tables keyed by static public key and by random 32-bit session/handshake index. Important symbols: `wg_pubkey_hashtable_*`, `wg_index_hashtable_*`, `index_hashtable_entry`.
Dependencies/integration: used by netlink config, handshake consume paths, and data packet decryption lookup. Risks/study notes: lookups rely on RCU plus `wg_peer_get_maybe_zero()`; index insertion is randomized with retry, not constant time, as noted in comments.
