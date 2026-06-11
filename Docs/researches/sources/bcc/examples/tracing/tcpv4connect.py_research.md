# Research: sources/bcc/examples/tracing/tcpv4connect.py

Source group: `group-000064-d6cd59fa5dfe`
Grouped report: `Docs/researches/groups/group-000064-d6cd59fa5dfe_research.md`

## `sources/bcc/examples/tracing/tcpv4connect.py`
Purpose: traces successful IPv4 `connect()` attempts at the kernel TCP layer and prints PID, comm, source IP, destination IP, and destination port. It correlates entry and return of `tcp_v4_connect`.

Important symbols/configuration: `currsock` caches `struct sock *` by PID on entry; the return probe reads `PT_REGS_RC(ctx)` and extracts `skc_rcv_saddr`, `skc_daddr`, `skc_dport` from `__sk_common` when `ret == 0`. User space parses tagged `bpf_trace_printk` output and converts addresses with `inet_ntoa`.

Dependencies/integration/risk/study notes: field access depends on kernel socket layout and assumes the socket is populated after a successful connect path. Failed connects are explicitly discarded after entry bookkeeping, so the header comment “all attempts are traced” does not match printed output.
