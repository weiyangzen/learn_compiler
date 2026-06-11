# Research: sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_sriov.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/libwx/wx_sriov.c`
- PF-side SR-IOV control and VF mailbox service for Wangxun NICs. It enables/disables VFs, allocates PF-side VF state/macvlan bookkeeping, pushes link/configuration to VFs, and processes VF mailbox requests.
- Key paths: `__wx_enable_sriov`, `wx_pci_sriov_enable/disable/configure`, `wx_msg_task`, `wx_vf_reset_msg`, `wx_rcv_msg_from_vf`, plus helpers for VF MAC/VLAN/macvlan, xcast mode, link state, queue reporting, and Rx/Tx gating.
- Depends on `struct wx` state from `wx_type.h`, mailbox protocol/constants from `wx_mbx.h`, register macros from `wx_type.h`, and shared helpers such as `wx_add_mac_filter`, `wx_set_vfta`, `wx_set_rx_mode`, `pci_enable_sriov`.
- Risks/study notes: resource cleanup is split between `wx_disable_sriov` and `wx_sriov_clear_data`; `__wx_enable_sriov` can leak `vfinfo` if `wx_alloc_vf_macvlans` fails after allocation; mailbox handlers trust PF/VF sequencing heavily via `clear_to_send`; `wx_write_qde`’s clear path uses `reg &= qde << i` with `qde==0`, which looks suspicious because it zeroes the whole register rather than a single bit.
