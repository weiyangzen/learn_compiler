# Research: sources/bpf-next/crypto/af_alg.c

Source group: `group-000968-168301b0aeb6`
Grouped report: `Docs/researches/groups/group-000968-168301b0aeb6_research.md`

## `sources/bpf-next/crypto/af_alg.c`
Core PF_ALG socket infrastructure for exposing crypto algorithms to userspace. It implements algorithm-type registration, socket creation/bind/accept, key-setting helpers, SGL lifecycle, wait/wakeup logic, and common send/receive buffer plumbing.

Important symbols: `af_alg_register_type()`, `af_alg_accept()`, `af_alg_sendmsg()`, `af_alg_get_rsgl()`, `af_alg_pull_tsgl()`, `af_alg_alloc_areq()`, and the `alg_proto_ops`/`alg_family`. Key-serial based key loading is optionally supported via the kernel keyring APIs.

Dependencies span sockets, security hooks, user-page pinning, key types, scatterlists, and the per-algorithm `af_alg_type` vtable. All `algif_*` protocol frontends depend on this file.

Risks/study notes: there is a lot of lifetime accounting across parent/accepted sockets, pinned pages, and async request objects. Only one in-flight AIO request is allowed per context. The CMSG parser is strict and rejects unknown `SOL_ALG` controls.
