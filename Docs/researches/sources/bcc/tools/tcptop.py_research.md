# Research: sources/bcc/tools/tcptop.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcptop.py`
- Purpose: top-like per-session TCP throughput summary for send and receive bytes.
- Important symbols: `sock_send`/`sock_recv` maps correlate kfunc entry with kretfunc size/ret values; per-family hash maps accumulate bytes keyed by pid/comm/local+remote addresses and ports; Python merges send/recv tables into `TCPSessionKey`.
- Dependencies/config: requires kfunc/kretfunc probes on `tcp_sendmsg` and `tcp_recvmsg`; optional PID/family/container filters; `/proc/loadavg` summary and screen clearing.
- Integration role: continuous throughput dashboard for live TCP traffic, newer than older kprobe-only variants.
- Risks/study notes: header comments say Linux `>5.5` only, and the implementation assumes kfunc support rather than probing/falling back; interval output clears maps each round, so only per-interval throughput is retained.
