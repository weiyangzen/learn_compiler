# Research: sources/bpf-next/crypto/algif_hash.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/algif_hash.c`
PF_ALG userspace frontend for hash/ahash algorithms. It supports incremental hashing across `sendmsg()` calls with `MSG_MORE`, finalization on `recvmsg()`, and state cloning on `accept()`.

Important symbols: `hash_sendmsg()`, `hash_recvmsg()`, `hash_accept()`, `hash_alloc_result()`, and `hash_accept_parent[_nokey]()`. The per-socket context embeds an `ahash_request`, result buffer, and temporary input SGL.

Dependencies include `crypto/hash.h`, `crypto/if_alg.h`, ahash export/import support, and AF_ALG parent/child socket handling. It exposes type `"hash"` to userspace.

Risks/study notes: correctness depends on `ctx->more` tracking and whether a prior result buffer exists. `accept()` exports/imports hash state only when mid-stream; algorithms lacking export/import support would fail here through the ahash layer. Zero-length semantics are explicitly handled.
