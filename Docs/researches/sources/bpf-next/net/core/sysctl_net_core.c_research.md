# Research: sources/bpf-next/net/core/sysctl_net_core.c

Source group: `group-004053-f92d75992b36`
Grouped report: `Docs/researches/groups/group-004053-f92d75992b36_research.md`

## `sources/bpf-next/net/core/sysctl_net_core.c`
- Purpose: defines `/proc/sys/net/core/*` sysctls for global core networking knobs and per-netns core settings.
- Important symbols: handlers `rps_default_mask_sysctl`, `rps_sock_flow_sysctl`, `flow_limit_cpu_sysctl`, `set_default_qdisc`, `proc_do_dev_weight`, `proc_do_rss_key`, `proc_do_skb_defer_max`; tables `net_core_table` and `netns_core_table`; per-net init `sysctl_core_net_init`; init entry `fs_initcall(sysctl_core_init)`.
- Configuration/state: exposes tuning for buffer sizes, backlog/budget, busy-poll, BPF JIT knobs, flow-limit/RPS/RFS, qdisc default, timestamp prequeue, GRO batching, high-order alloc disable, namespace inheritance, and more. Several entries are conditionally compiled by `CONFIG_RPS`, `CONFIG_NET_FLOW_LIMIT`, `CONFIG_NET_SCHED`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_BPF_JIT`.
- Dependencies: proc/sysctl framework, per-net registration, `net_hotdata`, RPS/RFS/flow-limit internals, qdisc layer, static keys, and BPF JIT globals.
- Integration role: operational control plane for many behaviors implemented elsewhere in `net/core`, including defaults consumed by `sock.c`.
- Risks: many writes mutate live global/static-key state; namespace handling is intentionally asymmetric, with some values writable only in `init_net` and cloned read-only elsewhere.
- Study notes: separate truly global knobs (`net_core_table`) from per-netns table cloning logic (`netns_core_table` plus `sysctl_core_net_init`).
