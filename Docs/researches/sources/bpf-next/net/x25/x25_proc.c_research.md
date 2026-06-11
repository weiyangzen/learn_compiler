# Research: sources/bpf-next/net/x25/x25_proc.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_proc.c`
- Purpose: procfs diagnostics for X.25 routes, sockets, and forwarding state.
- Important symbols/config: three seq-file views under `/proc/net/x25`: `route`, `socket`, `forward`; each has its own lock-aware seq ops.
- Dependencies/integration: reads global lists from route/socket/forward modules and only builds when `CONFIG_PROC_FS` is enabled.
- Risks/study notes: exposes live protocol internals like LCI, timers, queue sizes, and device bindings, useful for debugging state-machine issues.
