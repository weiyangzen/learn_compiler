# Research: sources/bpf-next/net/ipv4/protocol.c

Source group: `group-004068-361cb26fc564`
Grouped report: `Docs/researches/groups/group-004068-361cb26fc564_research.md`

## `sources/bpf-next/net/ipv4/protocol.c`
- Purpose: registration core for IPv4 protocol dispatch and offload tables.
- Important symbols: exported RCU arrays `inet_protos[]` and `inet_offloads[]`; `inet_add_protocol()/inet_del_protocol()` and `inet_add_offload()/inet_del_offload()` install/remove entries with `cmpxchg`; delete paths call `synchronize_net()`.
- Dependencies/configuration: minimal dependencies on net protocol/offload abstractions and synchronization primitives.
- Integration role: shared registry used by IPv4 protocol handlers and packet offload implementations.
- Risks: single slot per protocol number, no stacking; registration failure is just `-1`; callers must respect lifetime rules since deletion waits for network readers globally.
- Study notes: small but foundational. It is essentially a lockless publication API with RCU grace-period cleanup semantics.
