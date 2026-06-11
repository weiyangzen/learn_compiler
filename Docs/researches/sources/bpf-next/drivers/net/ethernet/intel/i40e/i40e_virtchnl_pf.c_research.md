# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.c

Source group: `group-002491-117028198ecd`
Grouped report: `Docs/researches/groups/group-002491-117028198ecd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_virtchnl_pf.c`
- Purpose: PF-side SR-IOV/VIRTCHNL control plane for Intel `i40e`; it owns VF lifecycle, VF resource allocation, reset handling, VF<->PF message dispatch, and host-admin `ndo_set_vf_*` operations.
- Important symbols: `i40e_vc_process_vf_msg()` is the main opcode dispatcher; `i40e_reset_vf()` / `i40e_reset_all_vfs()` implement hardware reset sequencing; `i40e_alloc_vf_res()` / `i40e_free_vf_res()` manage VSI/queue/vector resources; `i40e_vc_get_vf_resources_msg()` performs capability negotiation; `i40e_ndo_set_vf_*()` exposes host-driven MAC/VLAN/bandwidth/link/trust/spoofchk configuration.
- Dependencies/config: heavily uses `virtchnl` structs/opcodes, PF/VF/VSI types from `i40e.h`, HMC queue-context programming, Admin Queue helpers such as `i40e_aq_send_msg_to_vf()`, PCI SR-IOV helpers, and direct register programming via `wr32/rd32/i40e_write_rx_ctl`.
- Integration role: this is the PF counterpart to the `iavf` VF driver; resource/capability messages, queue maps, RSS config, ADq channels, RDMA IRQ maps, and link/reset events defined here must match VF expectations exactly.
- Risks: dense state-bit protocol (`INIT`, `ACTIVE`, `RESETTING`, `RESOURCES_LOADED`, host-disable bits) plus sleep/poll loops makes races and partial-reset edge cases the main maintenance hazard; queue/VSI translation is especially tricky with ADq; many handlers intentionally return success for policy denials to avoid breaking VF protocol semantics.
- Study notes: trace the lifecycle `i40e_alloc_vfs()` -> `i40e_reset_all_vfs()` -> VF `GET_VF_RESOURCES` -> queue/IRQ config -> enable queues; separately trace host-admin paths (`ndo_set_vf_mac`, `ndo_set_vf_port_vlan`, `ndo_set_vf_link_state`) because they reuse the same reset/resource machinery.
