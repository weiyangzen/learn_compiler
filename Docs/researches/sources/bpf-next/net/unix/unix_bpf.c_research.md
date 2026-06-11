# Research: sources/bpf-next/net/unix/unix_bpf.c

Source group: `group-004152-7a8bdef1dee1`
Grouped report: `Docs/researches/groups/group-004152-7a8bdef1dee1_research.md`

## `sources/bpf-next/net/unix/unix_bpf.c`
- Purpose: AF_UNIX sockmap/BPF integration, mainly custom `recvmsg` handling for psock queues and dynamic proto replacement.
- Important symbols/config: `unix_bpf_recvmsg()`, `unix_msg_wait_data()`, saved/rebuilt proto instances (`unix_dgram_bpf_prot`, `unix_stream_bpf_prot`), and update hooks `unix_dgram_bpf_update_proto()` / `unix_stream_bpf_update_proto()`.
- Dependencies: `sk_psock`, `sk_msg_recvmsg`, `sock_map_close`, `sock_map_unhash`, and the base AF_UNIX protos declared in `af_unix.c`.
- Integration role: when a Unix socket is attached to sockmap/psock infrastructure, this file swaps in BPF-aware proto methods without rewriting the main AF_UNIX implementation.
- Risks: proto swapping must be idempotent and reversible; stream mode keeps a held peer reference in `psock->sk_pair`. Queue arbitration between normal skb receive queues and psock ingress queues is subtle.
- Study notes: compare this to the TLS proto-rebuild pattern in `tls_main.c`; both subsystems wrap existing `struct proto` implementations rather than branching inside every call site.
