# Research: sources/bpf-next/include/net/tcp_states.h

Source group: `group-003841-c7f766a5d2b3`
Grouped report: `Docs/researches/groups/group-003841-c7f766a5d2b3_research.md`

## `sources/bpf-next/include/net/tcp_states.h`

- Purpose: canonical numeric TCP socket state definitions and bitmask forms for filtering/querying states.
- Important symbols/configuration: integer state enum (`TCP_ESTABLISHED` through `TCP_BOUND_INACTIVE`), `TCP_MAX_STATES`, `TCP_STATE_MASK`, `TCP_ACTION_FIN`, and per-state bitmasks `TCPF_*`.
- Dependencies: shared by TCP core, diag/proc tooling, and any code storing/querying `sk_state`.
- Integration role: gives stable ABI-like constants for state machines and user-visible reporting paths.
- Risks/study notes: enum ordering is semantically significant because masks use `1 << state`; adding/reordering states would ripple into filters and exported state values.
