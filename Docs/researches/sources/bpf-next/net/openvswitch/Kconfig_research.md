# Research: sources/bpf-next/net/openvswitch/Kconfig

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/Kconfig`
Purpose: feature matrix for the in-kernel Open vSwitch datapath and tunnel variants. Important configuration: `OPENVSWITCH` selects `NET_NSH`, MPLS, CRC32C, etc.; optional tunnel modules `OPENVSWITCH_GRE`, `OPENVSWITCH_VXLAN`, and `OPENVSWITCH_GENEVE` default to the main OVS setting and depend on the corresponding tunnel subsystems. Dependencies/integration: config expresses tight coupling to conntrack/NAT feature availability and ensures NSH support is present for OVS actions. Risks/study notes: the long conntrack dependency expression matters for kernel configurations where OVS silently disappears; tunnel features are separate modules, not implied in the main object list.
