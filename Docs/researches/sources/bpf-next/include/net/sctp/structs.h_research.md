# Research: sources/bpf-next/include/net/sctp/structs.h

Source group: `group-003839-8d41b4e9994c`
Grouped report: `Docs/researches/groups/group-003839-8d41b4e9994c_research.md`

## `sources/bpf-next/include/net/sctp/structs.h`
- Purpose: the core SCTP data-model header; defines nearly all major runtime objects and their relationships.
- Important symbols: `union sctp_addr`, global `sctp_globals`, `struct sctp_sock`, `sctp_cookie`, `sctp_chunk`, `sctp_packet`, `sctp_transport`, `sctp_inq`, `sctp_outq`, `sctp_bind_addr`, `sctp_endpoint`, `sctp_stream`, `sctp_association`, plus many helper macros and lifecycle/function prototypes.
- Dependencies/integration: pulls in auth, TSN map, ULP event/queue, interleave, generic radix tree, skb, routing, crypto, timers, and protocol headers. This is the central shared ABI inside the SCTP implementation.
- Risks: very high complexity and dense lifetime coupling: refcounts, timers, per-association/transport state, queues, peer capability bits, ADDIP/AUTH/RECONF/PR-SCTP/PLPMTUD state, and packed wire-derived storage all coexist. Many unions and bitfields are context-sensitive.
- Study notes: read in layers: socket/endpoint, packet/chunk, transport, stream, association. The comments are effectively the subsystem design doc and often map fields back to RFC concepts.
