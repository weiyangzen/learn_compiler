# Research: sources/bpf-next/net/openvswitch/openvswitch_trace.h

Source group: `group-004121-ab47a604427d`
Grouped report: `Docs/researches/groups/group-004121-ab47a604427d_research.md`

## `sources/bpf-next/net/openvswitch/openvswitch_trace.h`
- Purpose: declares OVS tracepoints for action execution and datapath upcalls.
- Important symbols: `TRACE_EVENT(ovs_do_execute_action, ...)` and `TRACE_EVENT(ovs_dp_upcall, ...)`.
- Dependencies: includes `linux/tracepoint.h` and `datapath.h`; references `sw_flow_key`, `dp_upcall_info`, skb metadata, and `nla_*` accessors.
- Integration role: observability surface for runtime packet/action behavior, especially key validity, recirculation, action type/length, and upcall routing.
- Risks: trace payload includes raw pointers (`dpaddr`, `skbaddr`, `keyaddr`, `action_data`); useful for debugging but not stable ABI. It dereferences `skb->dev->name`, so callers must only trace where skb device is valid.
- Study notes: `flow_key_valid` is derived from `SW_FLOW_KEY_INVALID` in `mac_proto`, making trace output directly reflect parsing success state.
