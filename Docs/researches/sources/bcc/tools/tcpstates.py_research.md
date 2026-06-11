# Research: sources/bcc/tools/tcpstates.py

Source group: `group-000082-9c6466eb09a0`
Grouped report: `Docs/researches/groups/group-000082-9c6466eb09a0_research.md`

## `sources/bcc/tools/tcpstates.py`
- Purpose: traces every TCP state transition with per-socket elapsed time in the previous state.
- Important symbols: `last` map from `sock*` to previous timestamp; per-event structs include `skaddr`, addresses, ports, old/new state, pid, comm, and `span_us`; optional `journal_fields()` maps events into systemd journal entries.
- Dependencies/config: prefers `sock:inet_sock_set_state` tracepoint, otherwise kprobe `tcp_set_state`; supports time/timestamp/wide/csv/journal/port/family filters.
- Integration role: transition-by-transition session-state timeline tool, more granular than `tcplife`.
- Risks/study notes: pid/comm are taken from the current context at transition time, which may not always represent the application that created the socket; journal logging depends on `systemd.journal` and adds custom `OBJECT_*` fields.
