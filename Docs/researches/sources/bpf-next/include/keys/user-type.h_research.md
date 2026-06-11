# Research: sources/bpf-next/include/keys/user-type.h

Source group: `group-003739-be2b1a7b9462`
Grouped report: `Docs/researches/groups/group-003739-be2b1a7b9462_research.md`

## `sources/bpf-next/include/keys/user-type.h`
User/logon key-type payload and lifecycle API, gated by `CONFIG_KEYS`. `struct user_key_payload` is RCU-managed, stores `datalen`, and aligns trailing data to `u64`; the header also exposes type objects, lifecycle hooks, and inline RCU/locked payload accessors. Risks: semantics rely on key-semaphore/RCU rules documented in the comments, so misuse is concurrency-sensitive.
