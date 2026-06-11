# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_sriov.c

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_sriov.c`
- Purpose: implements PF/VF SR-IOV control, VF mailbox command handling, VF state tracking, ndo VF operations, and SR-IOV enable/disable sequencing.
- Important symbols: module param `set_vf_link_state`, VF state mutators (`hinic_set_vf_mac`, `hinic_set_vf_vlan`, `hinic_set_vf_tx_rate`, `hinic_set_vf_spoofchk`, `hinic_set_vf_link_state`), PF mailbox handlers (`nic_pf_mbox_handler`, `cfg_mbx_pf_proc_vf_msg`), and `hinic_pci_sriov_enable/disable/configure`.
- Dependencies: depends on hardware mailbox/CMDQ infrastructure, port-control wrappers, VF bookkeeping in `struct vf_data_storage`, and PCI SR-IOV APIs. It also interacts with queue-page-size setup via `hinic_set_wq_page_size`.
- Integration role: this is the PF control plane for VFs. It persists PF-enforced policy in `vf_infos`, replays it on VF registration, forwards supported VF mailbox commands to firmware, and exposes Linux ndo hooks for admin operations.
- Risks: state is split between firmware and cached `vf_infos`; replay after VF register must stay consistent. Several operations treat firmware “unsupported” specially, producing mixed semantic returns. Removal/disable flows rely on state bits (`HINIC_SRIOV_ENABLE`, `HINIC_SRIOV_DISABLE`, `HINIC_FUNC_REMOVE`) and timing sleeps rather than stronger synchronization.
- Study notes: separate three concerns while reading: PF-admin ndo handlers, VF mailbox emulation/forwarding, and SR-IOV lifecycle. The VF ID mapping macros matter because hardware numbering starts at 1.
