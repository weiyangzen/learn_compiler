# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_vf.h

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_vf.h`
- VF mailbox protocol header: message IDs, attribute IDs for MAC/VLAN and lport state, and handler macro wrappers.
- Important symbols: `enum fm10k_vf_tlv_msg_id`, `enum fm10k_tlv_mac_vlan_attr_id`, `enum fm10k_tlv_lport_state_attr_id`, `FM10K_VF_MSG_*_HANDLER`, and `fm10k_vf_info`.
- Dependencies: `fm10k_type.h`, `fm10k_common.h`, and the generic TLV handler machinery.
- Integration role: defines the VF<->PF mailbox ABI consumed by `fm10k_vf.c` and PF-side VF message handlers in `fm10k_pf.c`.
- Risks: attribute numbering must stay consistent with handler result indexing; a mismatch here would silently corrupt message interpretation.
- Study notes: VF message space is small and focused: MSI-X rescan, MAC/VLAN operations, and lport state transitions.
