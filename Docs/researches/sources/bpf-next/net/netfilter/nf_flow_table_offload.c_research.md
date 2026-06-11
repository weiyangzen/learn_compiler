# Research: sources/bpf-next/net/netfilter/nf_flow_table_offload.c

Source group: `group-004110-cdfc7a92dc47`
Grouped report: `Docs/researches/groups/group-004110-cdfc7a92dc47_research.md`

## `sources/bpf-next/net/netfilter/nf_flow_table_offload.c`
- Purpose: translates `flow_offload` entries into TC flower/classifier offload rules, manages async add/delete/stats workqueues, and binds/unbinds devices for flowtable hardware offload.
- Important symbols: `nf_flow_rule_match()`, `nf_flow_rule_route_ipv4()/ipv6()`, `nf_flow_offload_add()/del()/stats()`, `flow_offload_work_handler()`, `nf_flow_table_offload_setup()`, `nf_flow_table_offload_init()/exit()`.
- Key configuration: `NF_FLOW_RULE_ACTION_MAX` bounds generated actions; three workqueues isolate add/delete/stats; `nf_flow_match` fills dissector key/mask state for flower offload; action builders emit mangle, checksum, tunnel, VLAN/PPPoE, and redirect steps.
- Dependencies: TC flow offload API, flow dissector keys, device lookup/refcounting, tunnel metadata (`lwtstate`), netfilter flowtable core, per-net flowtable stats.
- Integration role: this is the HW offload backend used when `nf_flowtable_hw_offload()` is enabled; core code schedules work here when flows are added, refreshed, or torn down.
- Risks: action budget exhaustion returns failures; device references in `FLOW_ACTION_REDIRECT` must be released in destroy path; match building assumes tuple/encap metadata is complete and consistent; bidirectional offload is flag-driven.
- Study notes: read `nf_flow_offload_rule_alloc()` together with `flowtable->type->action`; the separation is “build match”, then “build action list”, then “push rule through block callbacks”.
