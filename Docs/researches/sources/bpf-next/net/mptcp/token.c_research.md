# Research: sources/bpf-next/net/mptcp/token.c

Source group: `group-004102-a622fcb2bf0a`
Grouped report: `Docs/researches/groups/group-004102-a622fcb2bf0a_research.md`

## `sources/bpf-next/net/mptcp/token.c`
- Purpose: token allocation, lookup, promotion, iteration, and teardown for MPTCP connections and pending request sockets.
- Important symbols: `token_bucket`, `TOKEN_MAX_CHAIN_LEN`, bucket helpers (`token_bucket`, `__token_lookup_req`, `__token_lookup_msk`, `__token_bucket_busy`), creators (`mptcp_token_new_request`, `mptcp_token_new_connect`), transition (`mptcp_token_accept`), lookups (`mptcp_token_exists`, `mptcp_token_get_sock`, `mptcp_token_iter_next`), destroyers (`mptcp_token_destroy_request`, `mptcp_token_destroy`), init (`mptcp_token_init`).
- Dependencies/config: uses large system hash allocation, RCU/nulls hlist patterns, refcount-safe socket acquisition, MPTCP crypto key hashing, and socket protocol accounting via `sock_prot_inuse_add`.
- Integration role: provides the rendezvous key for MP_JOIN; request sockets temporarily own tokens until accepted, then the accepted `mptcp_sock` replaces the request entry in the same bucket.
- Risks: bucket chain length is capped at 4, so heavy collision domains can return `-EBUSY`; lookup correctness relies on RCU retry patterns and revalidation after ref acquisition; destroy paths must match insertion state exactly or leave stale tokens.
- Study notes: the file’s core invariant is “a token is either on a req chain or an msk chain, never both for steady state”; follow how `mptcp_token_accept` migrates between them without decrementing `chain_len`.
