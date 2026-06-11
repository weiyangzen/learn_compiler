# Research: sources/bpf-next/net/sched/cls_flower.c

Source group: `group-004131-b1da84809764`
Grouped report: `Docs/researches/groups/group-004131-b1da84809764_research.md`

## `sources/bpf-next/net/sched/cls_flower.c`
Purpose: tc `flower` classifier implementation. It builds rich flow keys from skb metadata and packet dissection, stores masked filters in per-mask hash tables, supports software match, template constraints, netlink encode/decode, and hardware offload/reoffload.

Important symbols/configuration: `fl_flow_key` mirrors many `flow_dissector_key_*` types; `fl_flow_mask` owns a mask key, computed byte range, dissector, filter hash table, and refcount; `cls_fl_filter` stores the concrete key, masked key, actions, class result, offload state, and RCU lifetime. Netlink ABI is driven by `fl_policy` and nested policies for tunnel/MPLS/CFM options. `fl_ct_info_to_flower_map`, `TCA_FLOWER_KEY_*_POLICY_MASK`, and `CONFIG_NF_CONNTRACK*` gates shape conntrack and flag behavior.

Dependencies: heavy use of `flow_dissector`, `rhashtable`, `idr`, RCU/workqueue cleanup, tc action APIs (`tcf_exts_*`), offload callbacks (`tc_setup_cb_*`), and many protocol helpers for VLAN/MPLS/Geneve/VXLAN/ERSPAN/GTP/PFCP/PPP/CFM/IPsec.

Integration role: `fl_classify()` iterates masks, dissects only masked fields, hashes masked keys, then executes bound tc actions. `fl_change()` parses netlink attributes into key/mask pairs, allocates or reuses shared masks, inserts/replaces filters, and synchronizes software state with hardware. Dump paths (`fl_dump*`) reserialize the same ABI. Template helpers let chains advertise mask expectations to drivers.

Risks: complex lifetime rules around mask/filter replacement, RCU lookup, and deferred frees; correctness depends on `fl_mask_update_range()` and exact masked-byte alignment; tunnel option parsing requires key/mask length parity; range-port logic is linear over `mask->filters`; many protocol branches depend on subtle `n_proto` rewriting (VLAN, PPPoE, MPLS) and compile-time conntrack features.

Study notes: start with `fl_change()`, `fl_set_key()`, `fl_init_dissector()`, and `fl_classify()` as the core data path. Then trace offload via `fl_hw_replace_filter()`/`fl_reoffload()`. For ABI work, inspect `fl_policy`, `fl_set_enc_opt()`, and `fl_dump_key()` together.
