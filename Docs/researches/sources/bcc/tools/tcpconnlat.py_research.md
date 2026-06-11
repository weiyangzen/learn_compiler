# Research: sources/bcc/tools/tcpconnlat.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpconnlat.py`
- Purpose: traces connect latency from `tcp_v{4,6}_connect` entry until `tcp_rcv_state_process` observes handshake completion.
- Important symbols: `start` map from `sock*` to `info_t{ts,pid,task}`; emit structs include `delta_us`; optional minimum-latency compile-time filter via `MIN_LATENCY`.
- Dependencies/config: kprobes on `tcp_v4_connect`, `tcp_v6_connect`, and `tcp_rcv_state_process`; PID and family filters; optional LPORT display.
- Integration role: active-connect latency tracer focused on successful handshakes.
- Risks/study notes: start entries are only deleted on emit, so failed/aborted connects can leave stale sockets in the map; completion relies on a specific TCP state path and is explicitly described as a kprobe-era workaround pending tracepoints.
