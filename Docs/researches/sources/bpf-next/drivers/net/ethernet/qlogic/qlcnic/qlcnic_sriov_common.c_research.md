# Research: sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_common.c

Source group: `group-002628-ed28241e9a5a`
Grouped report: `Docs/researches/groups/group-002628-ed28241e9a5a_research.md`

## `sources/bpf-next/drivers/net/ethernet/qlogic/qlcnic/qlcnic_sriov_common.c`
- Purpose: implements the shared SR-IOV runtime for both VF and PF sides: back-channel transaction transport, VF initialization, async mailbox forwarding, VLAN ACL handling, and VF IDC/reset polling.
- Important symbols: VF hardware/nic ops tables (`qlcnic_sriov_vf_hw_ops`, `qlcnic_sriov_vf_ops`), back-channel mailbox metadata `qlcnic_sriov_bc_mbx_tbl`, init/cleanup entrypoints (`qlcnic_sriov_init`, `qlcnic_sriov_cleanup`, `qlcnic_sriov_vf_init`, `qlcnic_sriov_vf_set_ops`, `qlcnic_sriov_vf_register_map`), transaction machinery (`qlcnic_sriov_prepare_bc_hdr`, `qlcnic_sriov_send_bc_cmd`, `__qlcnic_sriov_issue_cmd`, `qlcnic_sriov_handle_bc_event`), and guest-VLAN helpers.
- Dependencies: depends on 83xx hardware/mailbox helpers from `qlcnic_83xx_hw.h` plus the SR-IOV ABI/types from `qlcnic_sriov.h`. Uses Linux workqueues, completions, list/spinlock primitives, netdev multicast helpers, and PCI SR-IOV config accessors.
- Integration role: this is the transport/control plane glue that lets a VF present normal `qlcnic` mailbox operations while actually tunneling many requests over the PF-managed back channel.
- Risks: `trans_counter` increment in `__qlcnic_sriov_issue_cmd()` is not visibly serialized; `qlcnic_sriov_cleanup_async_list()` frees queued async commands without calling `qlcnic_free_mbx_args()`, so unprocessed async mailbox argument buffers may leak; the state machine is spread across workqueue callbacks and bitflags, so missed completions or wrong state bits can deadlock command flow; `qlcnic_sriov_schedule_bc_cmd()` ignores its `func` argument and always queues `vf->trans_work`, so the signature is more generic than the implementation.
- Study notes: there are two back-channel message classes: driver-private BC commands (`QLC_BC_CMD`) and tunneled firmware mailbox commands; multi-fragment payload support is explicit and driven by `QLC_BC_PAYLOAD_SZ`; VF liveness/reset recovery is polled through IDC states rather than relying purely on interrupts.
