# Research: sources/bpf-next/drivers/net/dsa/sja1105/sja1105_flower.c

Source group: `group-002376-735ff7cf043f`
Grouped report: `Docs/researches/groups/group-002376-735ff7cf043f_research.md`

## `sources/bpf-next/drivers/net/dsa/sja1105/sja1105_flower.c`
Purpose: implements tc flower offload for this switch family, covering port/TC policers, broadcast policers, VL redirect/drop/trap rules, and gate actions.

Important symbols/configuration: `sja1105_rule_find` locates per-cookie rules in `priv->flow_block.rules`; `sja1105_find_free_l2_policer` allocates from `l2_policer_used`; `sja1105_setup_bcast_policer` and `_tc_policer` rewrite the static L2 policing table then call `sja1105_static_config_reload`; `sja1105_flower_parse_key` accepts only a small subset of dissector keys and maps them into `struct sja1105_key`; `sja1105_cls_flower_add/del/stats` are the DSA-facing entry points.

Dependencies: relies on flow dissector/action APIs, netlink extack reporting, the static config table `BLK_IDX_L2_POLICING`, VL helper functions from `sja1105_vl.h`, and DSA topology helpers for trap/redirect destinations.

Integration role: this is the policy layer for switchdev flower offload. It shares state with main-driver reset-sensitive configuration through `static_config_reload` and uses `flow_block.rules` for lifecycle tracking.

Risks: offload support is intentionally narrow; unsupported masks or action combinations fail early. Rule creation mutates shared policer indirection entries across all attached ports in a rule’s `port_mask`, so cookie reuse semantics matter. Reload-based programming means these operations are more disruptive than dynamic-config-only updates.

Study notes: the key parser is the best summary of what hardware matching is actually exposed here. `FLOW_ACTION_GATE` requires a paired redirect/trap path before scheduling reload.
