# Research: sources/bcc/tools/tcplife.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcplife.py`
- Purpose: traces full TCP session lifespan and throughput summary on close, using a tracepoint when available and falling back to `tcp_set_state` kprobe otherwise.
- Important symbols: `birth` map stores start timestamp by `sock*`; `whoami` caches pid/comm on `SYN_SENT` or `LAST_ACK`; output structs carry packed ports, rx/tx bytes, span, and comm.
- Dependencies/config: `sock:inet_sock_set_state` preferred over kprobe; PID/localport/remoteport/family filters are substituted into the program; supports wide/csv/time/timestamp output.
- Integration role: long-lived session summary tool, not per-packet tracing, so lower overhead than send/recv probes.
- Risks/study notes: PID/comm attribution is explicitly “best effort”; birth timestamps are recorded before PID filtering because early states may not have reliable task context; filter code deletes `birth` on rejected ports to avoid stale entries.
