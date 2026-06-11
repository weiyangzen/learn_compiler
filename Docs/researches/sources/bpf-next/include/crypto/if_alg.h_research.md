# Research: sources/bpf-next/include/crypto/if_alg.h

Source group: `group-003714-08a9d86dd4b7`
Grouped report: `Docs/researches/groups/group-003714-08a9d86dd4b7_research.md`

## `sources/bpf-next/include/crypto/if_alg.h`
AF_ALG userspace socket interface internals: `alg_sock`, `af_alg_ctx`, `af_alg_async_req`, and `af_alg_type` define per-socket state, async request layout, and algorithm backends for AEAD/skcipher. It depends on net sockets, scatterlists, and crypto request types; integration is the bridge between `AF_ALG` syscalls and kernel crypto implementations. Main risks are refcount/lifetime mistakes, send/recv buffer accounting via `used`/`rcvused`, SG pinning, and IV/AAD state carried across partial operations; study with focus on `accept*`, `sendmsg`, poll, and SG helpers.
