# Research: sources/bpf-next/include/uapi/linux/openvswitch.h

Source group: `group-003878-ee2e5a2d5cc0`
Grouped report: `Docs/researches/groups/group-003878-ee2e5a2d5cc0_research.md`

## `sources/bpf-next/include/uapi/linux/openvswitch.h`
Purpose: the main Open vSwitch generic-netlink UAPI, spanning datapaths, packets, vports, flows, actions, meters, conntrack limits, and tunnel metadata. Important integration symbols are the family/version names (`OVS_*_FAMILY`), command/attribute enums (`ovs_datapath_attr`, `ovs_packet_attr`, `ovs_vport_attr`, `ovs_flow_attr`, `ovs_action_attr`, etc.), and protocol structs for stats, keys, tunnel data, MPLS/VLAN actions, conntrack, meters, and NSH. Risks/study: this header is highly nested, endian-sensitive (`__be*` fields), and partially split by `__KERNEL__`, so tooling must serialize netlink attributes exactly and respect that some numeric slots are historically squatted or reserved for compatibility.
