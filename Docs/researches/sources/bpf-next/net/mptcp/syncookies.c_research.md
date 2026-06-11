# Research: sources/bpf-next/net/mptcp/syncookies.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/mptcp/syncookies.c`
- Purpose: best-effort auxiliary state store for MP_JOIN when TCP syncookies are in use, because cookie ACKs do not carry enough MPTCP state to reconstruct JOIN directly.
- Important symbols: `join_entry` table, `COOKIE_JOIN_SLOTS`, `mptcp_join_entry_hash`, writer `subflow_init_req_cookie_join_save`, reader `mptcp_token_join_cookie_init_state`, init `mptcp_join_cookie_init`.
- Dependencies/config: depends on `protocol.h`, `mptcp_token_get_sock`, request-sock layout (`subflow_req->sk.req.ireq_net`), skb sequence metadata, per-slot spinlocks, and `net_hash_mix`.
- Integration role: called from `subflow.c` during syncookie MP_JOIN SYN/SYNACK handling to stash and later restore token/nonces/IDs plus acquire the owning `mptcp_sock`.
- Risks: fixed-size hash table with overwrite-on-collision behavior, no timeout/aging, and only “best effort” validation; correctness depends on hash matching between SYN and ACK and on prompt consumption before another JOIN reuses the slot.
- Study notes: this is intentionally narrow in scope; it does not verify HMAC itself, only reconstructs enough state so later JOIN ACK validation in `subflow.c` can proceed.
