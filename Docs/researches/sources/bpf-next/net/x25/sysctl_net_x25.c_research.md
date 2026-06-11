# Research: sources/bpf-next/net/x25/sysctl_net_x25.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/sysctl_net_x25.c`
- Purpose: `/proc/sys/net/x25` registration for protocol timers and forwarding control.
- Important symbols/config: exports timeout knobs for restart/call/reset/clear/ack-holdback and boolean-ish `x25_forward`; uses `proc_dointvec_minmax` with 1–300 second bounds for timers.
- Dependencies/integration: writes directly into global variables declared in `af_x25.c`.
- Risks/study notes: forwarding enable is unrestricted by bounds here; behavioral validation is left to consumers.
