# Research: sources/bpf-next/net/sched/act_mirred.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_mirred.c`
- Purpose: full TC mirror/redirect action implementation, supporting egress/ingress mirror and redirect to either a single device or a block of ports; runtime forwarding is centered in `tcf_mirred_act()` and `tcf_mirred_to_dev()`.
- Important symbols/deps: `tcf_mirred_init()` parses `TCA_MIRRED_PARMS` plus optional `TCA_MIRRED_BLOCKID`; `tcf_mirred_to_dev()` handles loop checks, clone-vs-reinsert, conntrack reset, dst dropping, header position fixes, and actual forwarding via `dev_queue_xmit()`, `netif_rx()`, or `netif_receive_skb()`. Device lifetime is managed with RCU, `netdev_put()`, and a global `mirred_list` plus `NETDEV_UNREGISTER` notifier.
- Risks/study notes: loop prevention is split between same-dev ingress/egress checks and per-CPU `sched_mirred_nest` recursion limits; bugs here would be catastrophic. Block redirect has special “mirror all but redirect last” behavior. Offload support maps only canonical mirror/redirect modes to `FLOW_ACTION_*`, so study both control-plane validation and data-path forwarding together.
