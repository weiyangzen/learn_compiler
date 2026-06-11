# Research: sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_vf.c

Source group: `group-002485-4cb571f2381f`
Grouped report: `Docs/researches/groups/group-002485-4cb571f2381f_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/fm10k/fm10k_vf.c`
- VF-side FM10K implementation: stop/reset/init, mailbox-driven MAC/VLAN and port-state control, multicast/unicast requests, and VF stats/ops registration.
- Important symbols: `fm10k_stop_hw_vf`, `fm10k_reset_hw_vf`, `fm10k_init_hw_vf`, `fm10k_msg_mac_vlan_vf`, `fm10k_update_uc_addr_vf`, `fm10k_update_mc_addr_vf`, `fm10k_update_lport_state_vf`, `fm10k_update_xcast_mode_vf`, and `fm10k_vf_info`.
- Dependencies: register/structure macros from `fm10k_type.h`, VF message IDs/attrs from `fm10k_vf.h`, TLV helpers from `fm10k_tlv.*`, and generic helpers such as `fm10k_stop_hw_generic`, `fm10k_disable_queues_generic`, `fm10k_pfvf_mbx_init`.
- Integration role: complements `fm10k_pf.c`; the VF mostly requests policy changes over mailbox, while the PF enforces them and pushes bootstrap data back through special registers and messages.
- Risks: VF queue discovery depends on reading inverted register values to detect ownership and resource count; MAC/VLAN changes are constrained by PF-provided permanent MAC and VLAN override policy; `configure_dglort_map_vf` is an explicit stub.
- Study notes: VF initialization learns `default_vid` from `TXQCTL(0)` and `itr_scale` from overloaded `TDLEN(0)`; port readiness is represented by `hw->mac.dglort_map` being changed from `NONE` to `ZERO`.
