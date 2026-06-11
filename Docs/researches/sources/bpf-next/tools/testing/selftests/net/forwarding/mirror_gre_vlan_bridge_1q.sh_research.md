# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_vlan_bridge_1q.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_vlan_bridge_1q.sh`
Purpose: rich GRE mirror test for VLAN devices layered on a VLAN-aware bridge, covering normal forwarding, forbidden CPU VLAN, forbidden egress VLAN, untagged egress, FDB roaming, and STP changes; important symbols are `br1.555`, `test_span_gre_{forbidden_cpu,forbidden_egress,untagged_egress,fdb_roaming}`, and temporary rp_filter relaxation; it depends on `mirror_gre_topo_lib.sh`, `mirror_gre_lib.sh`, `mirror_lib.sh`, and ARP priming; study notes: this is one of the most behavior-dense scripts in the subset and encodes several bridge/VLAN control-plane assumptions explicitly.
