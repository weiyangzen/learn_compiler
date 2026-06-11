# Research: sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l2_drops.sh

Source group: `group-004611-b923f1bf527a`
Grouped report: `Docs/researches/groups/group-004611-b923f1bf527a_research.md`

## `sources/bpf-next/tools/testing/selftests/drivers/net/mlxsw/devlink_trap_l2_drops.sh`
- Purpose: validates L2 drop traps under bridge conditions.
- Key symbols/config: covers `source_mac_is_multicast`, `vlan_tag_mismatch`, `ingress_vlan_filter`, `ingress_spanning_tree_filter`, `port_list_is_empty`, `port_loopback_filter`, and `locked_port`. The common pattern is “force drop condition, assert trap/drop, remove condition, assert forwarding resumes”.
- Dependencies/integration: uses bridge + clsact topology from `tc_common.sh`/`lib.sh`, and devlink trap helpers from `devlink_lib.sh`.
- Risks/study notes: the script mutates bridge state deeply (`flood`, `mcast_flood`, STP state, `locked`, learning, FDB entries), so restoration order matters. The `locked_port_*` tests are especially useful for understanding bridge locked-port semantics as surfaced through devlink traps.
