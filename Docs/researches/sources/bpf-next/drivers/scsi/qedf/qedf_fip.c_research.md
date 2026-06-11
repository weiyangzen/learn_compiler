# Research: sources/bpf-next/drivers/scsi/qedf/qedf_fip.c

Source group: `group-003254-e99a7d51699b`
Grouped report: `Docs/researches/groups/group-003254-e99a7d51699b_research.md`

## `sources/bpf-next/drivers/scsi/qedf/qedf_fip.c`
Handles LL2-based FIP send/receive duties not fully delegated to libfcoe, notably VLAN discovery/request handling and Clear Virtual Link processing.

- Important symbols: `qedf_fcoe_send_vlan_req()`, `qedf_fip_send()`, `qedf_fip_recv()`, helper `qedf_fcoe_process_vlan_resp()`, and `qedf_get_src_mac()`.
- Dependencies: Ethernet/VLAN headers, libfcoe FIP structures and controller receive path, LL2 transmit via `qed_ops->ll2->start_xmit`, and driver VLAN/link state in `struct qedf_ctx`.
- Integration role: bridges between firmware LL2 transport and libfcoe control-plane logic. VLAN responses are handled locally to update `qedf->vlan_id` and wake link-up waiters; most other FIP frames are passed upward to `fcoe_ctlr_recv()`.
- Risks: parsing uses raw offsets (`2 * ETH_ALEN + 2`) into SKB data and assumes frame layout. CVL reset logic is descriptor-driven and permissive by default on fabric-ID validity, so malformed/partial descriptors could affect behavior if upstream validation is weak.
- Study notes: `qedf_fip_send()` forcibly tags outgoing non-offload FIP traffic with the currently stored VLAN; that is a key integration detail with discovery/offload state.
