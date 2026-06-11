# Research: sources/bpf-next/include/linux/tcp.h

Source group: `group-003818-a500db819072`
Grouped report: `Docs/researches/groups/group-003818-a500db819072_research.md`

## `sources/bpf-next/include/linux/tcp.h`
- Purpose: major internal TCP header defining packet accessors, option/state structures, request sockets, full `tcp_sock`/`tcp_timewait_sock` layouts, and many small helpers.
- Important symbols: header helpers `tcp_hdr()`, `tcp_hdrlen()`, `tcp_optlen()`, `skb_tcp_all_headers()`; option structs `tcp_fastopen_cookie`, `tcp_sack_block`, `tcp_options_received`; socket types `tcp_request_sock`, `tcp_sock`, `tcp_timewait_sock`; TSQ enums/flags; helpers for Fast Open, MSS clamping, socket option setters, and timestamping.
- Configuration/dependencies: extensive dependency surface across skbuff, inet socket layers, timers, cacheline-group macros, BPF, TLS, MPTCP, SMC, TCP_AO/MD5, and UAPI `linux/tcp.h`; many fields are conditionally compiled.
- Integration role: this is a central data-model/inline-API contract for the TCP stack, congestion control, socket options, SYN handling, timewait handling, and BPF/socket extensions.
- Risks/study notes: `struct tcp_sock` is highly layout-sensitive and explicitly tied to cacheline documentation, so field reordering has performance and tooling implications; many helpers are safe in lockless listener contexts because they use `READ_ONCE`; config-dependent fields make out-of-tree code especially fragile if it peeks directly into structs.
