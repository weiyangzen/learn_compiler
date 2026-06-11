# Research: sources/bpf-next/net/x25/x25_timer.c

Source group: `group-004158-dbcbe5b0c60f`
Grouped report: `Docs/researches/groups/group-004158-dbcbe5b0c60f_research.md`

## `sources/bpf-next/net/x25/x25_timer.c`
- Purpose: socket heartbeat and protocol timer implementation for X.25 states.
- Important symbols/config: heartbeat uses `sk->sk_timer`; protocol timer `x25->timer` multiplexes T2/T21/T22/T23; `x25_do_timer_expiry()` maps current state to actions.
- Dependencies/integration: timers drive retransmit/clear/disconnect behavior used by `af_x25.c`, `x25_in.c`, and `x25_subr.c`.
- Risks/study notes: timer meaning is state-dependent rather than type-tagged, so stale or unexpected state transitions would be dangerous; user-owned socket cases defer work instead of racing.
