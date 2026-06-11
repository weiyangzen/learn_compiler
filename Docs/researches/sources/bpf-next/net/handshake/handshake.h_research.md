# Research: sources/bpf-next/net/handshake/handshake.h

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/handshake.h`
- Purpose: internal interface for the handshake subsystem.
- Important symbols: `struct handshake_net`, `struct handshake_req`, `struct handshake_proto`, flag enums, and prototypes for request/hash/netlink helpers.
- Dependencies/integration: shared across all handshake source files; models per-net pending state, per-request socket ownership, and protocol-specific callbacks.
- Risks/study notes: `hr_priv[]` is flexible-array private storage sized by `hp_privsize`, so protocol code must respect allocation sizing from `handshake_req_alloc()`.
