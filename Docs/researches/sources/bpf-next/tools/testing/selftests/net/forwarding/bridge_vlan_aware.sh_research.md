# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_vlan_aware.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_vlan_aware.sh`
VLAN-aware bridge smoke/regression suite for forwarding, learning, flooding, VLAN deletion, external-learn FDB behavior, alternate TPID handling, VID 0 (`802.1p`) acceptance, and untagged-drop behavior when no PVID exists. It integrates `bridge vlan`, `bridge fdb`, `tc`, `ethtool`, and Mausezahn; the most useful study targets are how non-802.1Q TPIDs are treated as untagged and how PVID/default-PVID changes affect ingress classification.
