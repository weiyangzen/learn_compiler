# Research: sources/bpf-next/include/uapi/linux/netfilter_bridge.h

Source group: `group-003876-cf0beb9e528f`
Grouped report: `Docs/researches/groups/group-003876-cf0beb9e528f_research.md`

## `sources/bpf-next/include/uapi/linux/netfilter_bridge.h`
Purpose: bridge-family hook numbers and priorities. Important symbols: `NF_BR_*` hooks, `NF_BR_NUMHOOKS`, `enum nf_br_hook_priorities`; depends on Ethernet/VLAN/PPPoE type headers. Integration role: shared constants for ebtables and bridge netfilter hook ordering; risks/study notes: priority values are ordering ABI for bridge path components.
