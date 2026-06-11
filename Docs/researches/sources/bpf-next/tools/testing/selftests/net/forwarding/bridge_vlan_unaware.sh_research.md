# Research: sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_vlan_unaware.sh

Source group: `group-004642-4f968798c776`
Grouped report: `Docs/researches/groups/group-004642-4f968798c776_research.md`

## `sources/bpf-next/tools/testing/selftests/net/forwarding/bridge_vlan_unaware.sh`
Baseline bridge test with `vlan_filtering 0`, covering ping, learning, flooding, and ensuring that adding/deleting PVID-like VLAN state on a port does not perturb VLAN-unaware forwarding. It is intentionally small and is best read as a control case against `bridge_vlan_aware.sh`.
