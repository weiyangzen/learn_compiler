# Research: sources/bpf-next/net/mptcp/sched.c

Source group: `group-004101-358f2e1cff00`
Grouped report: `Docs/researches/groups/group-004101-358f2e1cff00_research.md`

## `sources/bpf-next/net/mptcp/sched.c`

- Purpose: scheduler registry and default scheduler implementation for choosing which subflow should send new data or retransmissions.
- Important symbols/configuration: global RCU list `mptcp_sched_list`, lock `mptcp_sched_list_lock`, default ops `mptcp_sched_default`, registration helpers `mptcp_register_scheduler()` / `mptcp_unregister_scheduler()`, and per-socket hooks `mptcp_init_sched()`, `mptcp_release_sched()`, `mptcp_sched_get_send()`, `mptcp_sched_get_retrans()`.
- Dependencies: `protocol.h` scheduler interfaces, subflow selection helpers `mptcp_subflow_get_send()` / `mptcp_subflow_get_retrans()`, and module refcount helpers `bpf_try_module_get()` / `bpf_module_put()`.
- Integration role: `protocol.c` asks this layer to mark one or more subflows as `scheduled`; the default scheduler is intentionally thin and delegates real path choice to the transport heuristics in `protocol.c`.
- Risks: fallback mode bypasses custom scheduling and uses the first subflow only; callers short-circuit if any subflow already has `scheduled=true`, so custom schedulers must set and clear that bit consistently; unregister never removes the built-in default.
- Study notes: most “policy” is not here. The interesting send-path heuristics live in `mptcp_subflow_get_send()` and retransmission selection in `mptcp_subflow_get_retrans()` inside `protocol.c`.
