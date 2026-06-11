# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tc_lib.c

Source group: `group-002507-0be07b34f43f`
Grouped report: `Docs/researches/groups/group-002507-0be07b34f43f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/ice_tc_lib.c`
- Purpose: TC flower offload core for the ICE driver. It parses kernel `flow_cls_offload` rules into `ice_tc_flower_fltr`, converts matches into `ice_adv_lkup_elem[]`, chooses switch actions, programs/removes advanced switch rules, and replays them after reset.
- Important symbols/configuration: `ice_tc_count_lkups()` and `ice_tc_fill_rules()` are the rule-construction center; `ice_parse_cls_flower()` and helpers (`ice_tc_set_ipv4/ipv6`, `ice_tc_set_port`, `ice_parse_tunnel_attr`) translate dissector keys into bit flags from `ice_tc_lib.h`; `ice_eswitch_add_tc_fltr()` vs `ice_add_tc_flower_adv_fltr()` split switchdev/eswitch and regular advanced filtering paths; special LLDP handling uses `ice_is_fltr_pf_tx_lldp()`, `ice_pass_vf_tx_lldp()`, `ice_drop_vf_tx_lldp()`.
- Dependencies: heavy coupling to kernel flow dissector/action APIs, netdevice tunnel helpers (`netif_is_vxlan`, `netif_is_pfcp`, etc.), ICE HW rule programming (`ice_add_adv_rule`, `ice_rem_adv_rule_by_id`), metadata helpers (`ice_rule_add_*_metadata`), and VSI/PF/eswitch structures.
- Integration role: this is the translation layer between Linux TC semantics and hardware switch recipes. It also ties TC actions to VSI topology, ADQ queues/traffic classes, representor/uplink routing, and persistent filter bookkeeping via `pf->tc_flower_fltr_list`.
- Risks: lookup count must exactly match fill behavior or rule creation aborts; several unsupported combinations are rejected late by flag checks; direction inversion for representors is subtle; PFCP is treated as “non-tunneled” in some paths; ADQ implicitly injects DMAC matches, which can surprise rule behavior; LLDP rules have side effects on VF forwarding state.
- Study notes: trace the add path in order: `ice_add_cls_flower()` -> `ice_add_tc_fltr()` -> parse match -> parse action -> `ice_add_switch_fltr()` -> hardware add. For deletion/replay, focus on stored `rid/rule_id/dest_vsi_handle` and the LLDP special cases.
