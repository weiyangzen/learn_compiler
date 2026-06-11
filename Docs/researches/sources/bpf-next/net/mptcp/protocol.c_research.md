# Research: sources/bpf-next/net/mptcp/protocol.c

Source group: `group-004101-358f2e1cff00`
Grouped report: `Docs/researches/groups/group-004101-358f2e1cff00_research.md`

## `sources/bpf-next/net/mptcp/protocol.c`

- Purpose: core MPTCP protocol implementation. It defines the MPTCP socket `proto`, send/receive paths, retransmission and close state machines, fallback behavior, accept/listen/connect glue, workqueue processing, and per-CPU delegated subflow actions.
- Important symbols/configuration: `mptcp_prot`, `mptcp_stream_ops`, `mptcp_protosw`, IPv6 variants, `mptcp_worker`, `mptcp_retransmit_timer`, `mptcp_tout_timer`, `mptcp_sendmsg()`, `mptcp_recvmsg()`, `mptcp_data_ready()`, `mptcp_finish_join()`, `mptcp_close_ssk()`, and `__mptcp_try_fallback()`. `CONFIG_MPTCP_IPV6` gates major protocol branches.
- Dependencies: heavy TCP/inet core APIs, subflow code, PM hooks, scheduler hooks, token management, tracepoints, MIB stats, memcg/RFS/NAPI infrastructure, and helpers declared in `protocol.h`.
- Integration role: this file is the runtime hub. Subflows deliver TCP data into MPTCP queues here; the scheduler chooses subflows for transmit/retransmit here; PM code is notified of new connections/subflows/close here; socket syscalls land here through `proto_ops`.
- Risks: lock ordering is complex (`sk_lock`, MPTCP data lock, subflow socket locks, `fallback_lock`, BH/NAPI contexts); fallback and close paths special-case the first subflow lifetime; send-side fragmentation/retransmission and receive-side OFO coalescing are tightly coupled to sequence/accounting invariants.
- Study notes: a useful mental model is “MPTCP socket owns logical data sequence space and policy; subflow sockets own per-path TCP transport.” Read alongside `protocol.h` first, then trace one happy-path send, one receive, and one close/fallback path.
