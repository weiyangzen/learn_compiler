# Research: sources/bpf-next/net/openvswitch/datapath.c

Source group: `group-004120-60c7cdacd92e`
Grouped report: `Docs/researches/groups/group-004120-60c7cdacd92e_research.md`

## `sources/bpf-next/net/openvswitch/datapath.c`
Purpose: core OVS datapath implementation: per-net namespace lifecycle, generic-netlink control planes for datapaths/vports/flows/packet execute, miss upcalls, flow table operations, vport management, stats, and module init/teardown. Important symbols: `ovs_dp_process_packet()`, `ovs_dp_upcall()`, `queue_userspace_packet()`, `ovs_packet_cmd_execute()`, the `dp_*_genl_family` objects, flow/vport/datapath command handlers, `__dp_destroy()`, and per-net hooks `ovs_init_net()/ovs_exit_net()`. Dependencies/integration: orchestrates `flow_table`, `actions`, `meter`, `vport-*`, `conntrack`, and generic-netlink families defined across the OVS subtree; packets enter with `OVS_CB(skb)->input_vport` set and either hit a flow or get upcalled to userspace. Risks/study notes: most mutations require `ovs_mutex` while fast-path reads are RCU; upcall construction has many size/alignment branches and may clone/push VLAN tags before netlink export; PREEMPT_RT gets special per-CPU ownership locking around recursive action execution.
