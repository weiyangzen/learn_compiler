# Research: sources/bpf-next/net/sched/act_vlan.c

Source group: `group-004129-d6819ca2161c`
Grouped report: `Docs/researches/groups/group-004129-d6819ca2161c_research.md`

## `sources/bpf-next/net/sched/act_vlan.c`
- Purpose: VLAN/Ethernet header manipulation action supporting VLAN POP/PUSH/MODIFY and raw Ethernet POP_ETH/PUSH_ETH.
- Important symbols/deps: `tcf_vlan_act()` does ingress MAC-header restoration before calling VLAN helpers, handles both hw-accelerated and in-payload tags in MODIFY mode, and resets MAC length before returning. `tcf_vlan_init()` validates action-specific attrs, VID range, allowed protocols (`802.1Q` / `802.1AD`), and required source/destination MACs for `PUSH_ETH`.
- Risks/study notes: MODIFY is a no-op when no VLAN tag is present; PUSH forces `tcfv_push_prio_exists` true even if priority attr was omitted, which affects dump/offload serialization. Offload mapping is comprehensive, including `FLOW_ACTION_VLAN_PUSH_ETH` and `POP_ETH`.
