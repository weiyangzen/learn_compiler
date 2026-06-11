# Research: sources/bpf-next/crypto/algif_skcipher.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/algif_skcipher.c`
PF_ALG userspace frontend for symmetric key ciphers. It builds skcipher requests from AF_ALG SGLs, supports streaming state export/import for multi-part operations, and handles sync/AIO dispatch.

Important symbols: `skcipher_sendmsg()`, `_skcipher_recvmsg()`, `algif_skcipher_export()`, `algif_skcipher_done()`, `skcipher_check_key()`, and `skcipher_accept_parent[_nokey]()`. `CRYPTO_SKCIPHER_REQ_NOTFINAL` and `CRYPTO_SKCIPHER_REQ_CONT` are used to maintain continuation state across calls.

Dependencies include skcipher core APIs, AF_ALG TX/RX management, and transform state export/import support. Integration role: exposes type `"skcipher"` to userspace.

Risks/study notes: partial processing is chunk-size constrained; if more data is expected, only full chunks are processed. Stateful continuation depends on `crypto_skcipher_export()/import()` support and secure handling of `ctx->state`. IV storage is per child socket and copied from control messages via the generic AF_ALG path.
