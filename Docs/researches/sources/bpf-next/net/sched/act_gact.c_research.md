# Research: sources/bpf-next/net/sched/act_gact.c

Source group: `group-004128-b95cbd82e8f6`
Grouped report: `Docs/researches/groups/group-004128-b95cbd82e8f6_research.md`

## `sources/bpf-next/net/sched/act_gact.c`
- Purpose: generic action primitive implementing simple tc verbs such as accept, drop, trap, goto-chain, and optional probabilistic fallback behavior.
- Important symbols: `tcf_gact_act()`; optional probability helpers `gact_net_rand()` and `gact_determ()` under `CONFIG_GACT_PROB`; `tcf_gact_init()` validates and installs control action and probability settings; `tcf_gact_offload_act_setup()` maps supported cases to `FLOW_ACTION_*`.
- Dependencies/configuration: tc action core, optional `CONFIG_GACT_PROB`, flow offload integration.
- Integration role: base action used widely when a rule just needs a control opcode rather than protocol-aware processing.
- Risks: fallback probability config cannot use `goto chain`; some tc verbs (`continue`, `reclassify`, `pipe`) are intentionally not offloadable; probability fields rely on memory-ordering comments between init and fast path.
- Study notes: for many deployments this is the simplest “policy decision” action, so understanding its opcode mapping helps interpret tc filter graphs.
