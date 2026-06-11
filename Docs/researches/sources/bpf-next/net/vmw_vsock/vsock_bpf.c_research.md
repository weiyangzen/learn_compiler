# Research: sources/bpf-next/net/vmw_vsock/vsock_bpf.c

Source group: `group-004154-685cc84cfc00`
Grouped report: `Docs/researches/groups/group-004154-685cc84cfc00_research.md`

## `sources/bpf-next/net/vmw_vsock/vsock_bpf.c`
- Purpose: adds BPF sockmap/sk_msg support to vsock by swapping the socket proto operations.
- Important symbols: `vsock_bpf_recvmsg()`, `vsock_bpf_update_proto()`, `vsock_bpf_build_proto()`, `vsock_bpf_rebuild_protos()`. `vsock_prot_saved` plus `vsock_prot_lock` cache/rebuild the wrapped `struct proto`.
- Dependencies: `sk_psock`, sockmap helpers (`sock_map_close`, `sk_msg_recvmsg`, `sk_msg_is_readable`), core vsock recvmsg helpers, and transport capability `vsk->transport->read_skb`.
- Integration role: when a psock is attached, recvmsg first prefers BPF ingress queues; if queues are empty but regular vsock data exists, it falls back to native vsock receive logic.
- Risks: correctness depends on clean proto replacement/restoration and matching `saved_write_space`; races are handled with acquire/release pairs, but stale proto assumptions would be dangerous. Unsupported transports fail with `-EOPNOTSUPP`.
- Study notes: the key design is proto interposition, not a separate receive path; compare with `net/unix/unix_bpf.c` as noted in the file header.
