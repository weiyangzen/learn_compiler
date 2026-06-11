# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d_vlan.sh

Source group: `group-004643-e82e82dc7b1a`
Grouped report: `Docs/researches/groups/group-004643-e82e82dc7b1a_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/mirror_gre_bridge_1d_vlan.sh`
Purpose: variation of the 802.1d bridge underlay case where the egress path is a VLAN device, with extra tests for STP state sensitivity; important symbols are `vlan_create $swp3 555`, `full_test_span_gre_dir_vlan()`, and `full_test_span_gre_stp()`; it depends on the same mirror helper stack; study notes: comments acknowledge neighbor validity races after mirror installation and work around them with permanent neighbor entries before STP checks.
