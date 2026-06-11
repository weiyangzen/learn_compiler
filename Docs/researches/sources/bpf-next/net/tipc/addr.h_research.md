# Research: sources/bpf-next/net/tipc/addr.h

Source group: `group-004148-9dff20af0bc8`
Grouped report: `Docs/researches/groups/group-004148-9dff20af0bc8_research.md`

## `sources/bpf-next/net/tipc/addr.h`
- Purpose: declares TIPC address helpers and the internal `tipc_uaddr` layout used alongside `sockaddr_tipc`.
- Important symbols: `struct tipc_uaddr`, `tipc_uaddr()`, `tipc_uaddr_valid()`, and inline accessors like `tipc_own_addr`, `tipc_own_id`, `tipc_cluster_mask`, `tipc_scope2node`.
- Dependencies: UAPI TIPC types, net namespace access, and `struct tipc_net` from `core.h`.
- Integration role: shared address/identity vocabulary for the TIPC stack, especially socket/service address validation and node-local scope decisions.
- Risks/study notes: comment explicitly says `tipc_uaddr` must stay field-aligned and size-aligned with `sockaddr_tipc`; `tipc_uaddr_valid` only performs structural sanity checks, not semantic existence checks.
