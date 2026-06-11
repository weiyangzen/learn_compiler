# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_sriov.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_sriov.h`
- Purpose: declares SR-IOV state types, VF bookkeeping structs, VF-related firmware payloads, and exported ndo/lifecycle APIs.
- Important symbols: `OS_VF_ID_TO_HW`, `HW_VF_ID_TO_OS`, `enum hinic_sriov_state`, `struct hinic_sriov_info`, `struct vf_data_storage`, `struct hinic_port_mac_update`, `struct hinic_vf_vlan_config`.
- Dependencies: includes `hinic_hw_dev.h`, and uses kernel netdevice/PF-VF concepts indirectly through function prototypes.
- Integration role: shared contract between `hinic_main.c` and `hinic_sriov.c` for VF administration and removal coordination.
- Risks: `state` is an `unsigned long` bitmap with only enum indices for documentation; callers must use bitops consistently. `vf_data_storage` mixes policy, runtime registration, and hardware-programmed state in one struct.
- Study notes: use this header to decode the meaning of `vf_infos` fields when reading mailbox handlers and ndo VF operations.
