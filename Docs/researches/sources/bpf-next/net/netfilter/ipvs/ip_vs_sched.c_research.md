# Research: sources/bpf-next/net/netfilter/ipvs/ip_vs_sched.c

Source group: `group-004106-1f1aaa7d0b9b`
Grouped report: `Docs/researches/groups/group-004106-1f1aaa7d0b9b_research.md`

## `sources/bpf-next/net/netfilter/ipvs/ip_vs_sched.c`
This is the scheduler registry and binding layer. It manages the global `ip_vs_schedulers` list, module autoload by name (`request_module("ip_vs_%s")`), service binding/unbinding (`ip_vs_bind_scheduler`, `ip_vs_unbind_scheduler`), refcounting via `ip_vs_use_count_inc/dec`, and error reporting via exported `ip_vs_scheduler_err`. Dependencies are on scheduler modules registering `struct ip_vs_scheduler` descriptors and on IPVS service objects holding `scheduler`/`sched_data`. Integration role is core infrastructure: every scheduling module routes through this file. Risks are mostly lifecycle and module-ref issues rather than algorithmic ones.
