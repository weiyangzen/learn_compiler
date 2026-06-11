# Research: sources/bcc/tools/tcpconnect.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpconnect.py`
- Purpose: traces outbound TCP connect attempts or counts them by flow, with optional DNS correlation.
- Important symbols: `currsock` caches `tid -> sock*`; perf outputs `ipv4_events`/`ipv6_events`; count maps `ipv4_count`/`ipv6_count`; optional DNS program tracks UDP port 53 responses in `dns_events`.
- Dependencies/config: kprobes/kretprobes on `tcp_v4_connect` and `tcp_v6_connect`; optional container filtering, PID/UID/family/port filters; DNS mode requires `dnslib` and `cachetools`.
- Integration role: client-side TCP connection tracer with a heuristic side-channel for likely DNS names.
- Risks/study notes: DNS correlation is best-effort and response-based, not definitive request/flow matching; failed connects are dropped on nonzero return before socket fields are read; `-c/--count` and `-d/--dns` are intentionally incompatible.
