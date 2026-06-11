# Research: sources/bpf-next/drivers/net/ethernet/intel/ice/virt/virtchnl.c

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/ice/virt/virtchnl.c`
- Purpose: central VF mailbox dispatcher and policy layer for the `ice` driver. It negotiates capabilities, validates mailbox requests, sends replies/events, and routes opcodes to per-mode handler tables.
- Important symbols: `ice_vc_send_msg_to_vf()` wraps AQ mailbox sends; `ice_vc_process_vf_msg()` is the main dispatch loop; `ice_virtchnl_dflt_ops` and `ice_virtchnl_repr_ops` select normal versus representor behavior. Capability/resource negotiation is in `ice_vc_get_vf_res_msg()`. This excerpt also includes MAC/VLAN/RSS/PTP/QoS handlers and many guard helpers.
- Dependencies: depends on virtchnl ABI types/opcodes, VF state bits, allowlist logic, VLAN ops tables, queue configuration helpers, RSS handlers from `rss.c`, and many PF/VSI filter/adminq helpers.
- Integration role: this is the top-level control-plane entry for SR-IOV VFs. It mediates what features a VF may use, translates mailbox ops into internal driver calls, and keeps VF state (`driver_caps`, MAC cache, VLAN strip flags, promisc bits, etc.) coherent with negotiated capabilities.
- Risks: policy is distributed across many small helpers, so capability/state mismatches are easy to introduce. Several paths intentionally “lie” to untrusted VFs by returning success while ignoring a request; that preserves guest behavior but can complicate debugging. Default and representor op tables must stay in sync for new opcodes; the comment warns about this manually.
- Study notes: start with `ice_vc_process_vf_msg()` to see the mailbox lifecycle, then read `ice_vc_get_vf_res_msg()` because it defines what later opcodes are even legal. The MAC/VLAN sections are more about privilege and negotiated-mode policy than raw hardware programming.
