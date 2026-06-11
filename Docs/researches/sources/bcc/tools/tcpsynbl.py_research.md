# Research: sources/bcc/tools/tcpsynbl.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpsynbl.py`
- Purpose: shows the distribution of current SYN backlog occupancy relative to maximum backlog.
- Important symbols: histogram `dist` keyed by `{backlog, slot}` where `backlog` is `sk_max_ack_backlog` and `slot` is `log2(sk_ack_backlog)`.
- Dependencies/config: simple kprobe on `tcp_v4_syn_recv_sock` and/or `tcp_v6_syn_recv_sock`; prints once on Ctrl-C.
- Integration role: minimal backlog-pressure inspection tool for listening sockets.
- Risks/study notes: no PID/port filtering and no interval mode; it measures the listen socket backlog seen at SYN-recv socket creation time, not application accept latency directly.
