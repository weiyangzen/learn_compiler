# Research: sources/bpf-next/net/bridge/br_input.c

Source group: `group-004038-e537d431cf2d`
Grouped report: `Docs/researches/groups/group-004038-e537d431cf2d_research.md`

## `sources/bpf-next/net/bridge/br_input.c`
Purpose: bridge ingress receive path, from RX handler entry through VLAN/STP filtering, source learning, FDB/MDB lookup, flooding/forwarding decisions, proxy suppression, and local delivery.

- `br_handle_frame` is the RX handler. It rejects loopback and invalid source MACs, clears bridge skb control state, handles VLAN tunnel metadata, special-cases link-local MAC destinations, optionally dispatches protocol-specific handlers via `br_process_frame_type`, and then enters bridge prerouting.
- `nf_hook_bridge_pre` runs `NF_BR_PRE_ROUTING` manually when bridge netfilter is enabled; otherwise it calls `br_handle_frame_finish` directly.
- `br_handle_frame_finish` is the main decision engine: ingress VLAN admission via `br_allowed_ingress`, locked-port/MAB checks, switchdev frame marking, source learning via `br_fdb_update`, multicast classification and MDB lookup, proxy ARP/ND suppression, unicast FDB lookup, and finally `br_forward`, `br_flood`, or `br_multicast_flood`. Local delivery uses `br_pass_frame_up`.
- Special ingress learning for locally delivered reserved frames is handled by `__br_handle_local_finish` / `br_handle_local_finish`.
- Integration role: this file is the front door for normal software bridging. It depends on [br_fdb.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_fdb.c) for learning and lookup, [br_forward.c](/home/sansha/Github/learn_compiler/sources/bpf-next/net/bridge/br_forward.c) for egress, multicast code for MDB/router behavior, and bridge netfilter.
- Risks/study notes: behavior depends on several concurrent state machines at once (port STP/MST state, VLAN state, port lock/MAB, multicast snooping, proxy suppression); link-local destination handling intentionally bypasses normal forwarding in some cases; `BROPT_FDB_LOCAL_VLAN_0` adds a fallback lookup path only for local entries.
