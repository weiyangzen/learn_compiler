# Research: sources/bpf-next/net/ipv4/tcp_bpf.c

Source group: `group-004071-d7276d50b9c9`
Grouped report: `Docs/researches/groups/group-004071-d7276d50b9c9_research.md`

## `sources/bpf-next/net/ipv4/tcp_bpf.c`
- Purpose: installs BPF-aware TCP send/receive/proto overrides for `sk_msg`, sockmap/sockhash redirection, ingress queuing, and optional stream-parser based receive paths.
- Important symbols/config: `tcp_bpf_sendmsg_redir()`, `tcp_bpf_push()`, `bpf_tcp_ingress()`, `tcp_bpf_recvmsg[_parser]()`, `tcp_bpf_send_verdict()`, `tcp_bpf_update_proto()`, `tcp_bpf_clone()`. Proto variants are stored in `tcp_bpf_prots[ipv4/ipv6][BASE/TX/RX/TXRX]`.
- Core logic: send path copies userspace data into `sk_msg`, runs psock verdict (`PASS`, `REDIRECT`, `DROP`), then either transmits with `tcp_sendmsg_locked()` using `MSG_SPLICE_PAGES` or redirects; receive path can read from psock ingress messages or fall back to normal `tcp_recvmsg`.
- Dependencies/integration: depends on `sk_psock`, `sk_msg`, TLS TX ULP (`tls_sw_has_ctx_tx()`), stream parser support, socket proto replacement via `sock_replace_proto()`, and BPF psock program hooks.
- Concurrency/integration role: careful lock/RCU/refcount handling around `sk_psock_get/put`, `lock_sock`, ingress wait queues, and temporary proto replacement. IPv6 proto templates are lazily rebuilt if base ops change.
- Risks: subtle memory accounting (`sk_mem_charge/uncharge`, `sk_rmem_alloc`), verdict state machine persistence across cork/apply-bytes, and lock dropping around redirect make this easy to regress. `tcp_bpf_assert_proto_ops()` shows assumptions about unchanged default proto callbacks.
- Study notes: this is the central TCP/BPF transport glue, not a congestion-control file. Read alongside sockmap/sk_msg helpers if expanding research.
