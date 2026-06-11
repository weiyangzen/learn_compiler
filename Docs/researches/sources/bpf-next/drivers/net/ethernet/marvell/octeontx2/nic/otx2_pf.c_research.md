# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_pf.c

Source group: `group-002541-5e177e8d914e`
Grouped report: `Docs/researches/groups/group-002541-5e177e8d914e_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_pf.c`
- Main PF driver implementation: PCI probe/remove, mailbox plumbing with AF and VFs, IRQ registration, queue/NAPI lifecycle, SR-IOV/FLR handling, netdev ops, XDP, VF config, QoS/PFC integration, and hardware resource bring-up/teardown.
- Important symbols: `otx2_probe()`, `otx2_open()`, `otx2_stop()`, `otx2_netdev_ops`, mailbox handlers (`otx2_pfaf_mbox_*`, `otx2_pfvf_mbox_*`), `otx2_init_hw_resources()`, `otx2_select_queue()`, `otx2_xdp_setup()`, `otx2_sriov_enable()/disable()`.
- Dependencies: nearly every helper module in this subset plus PCI/MSI-X, workqueues, NAPI, XDP, IOMMU, PTP, IPsec, QoS, MACsec, devlink, DCB, and representor support.
- Integration role: orchestration layer for the whole driver. It binds hardware resources to Linux netdev semantics and mediates every control/data-plane transition.
- Risks: error handling is complex and stateful. `otx2_ndc_sync()` logs `"NDC sync operation failed"` when `otx2_sync_mbox_msg()` returns `0`, which is inverted. VF mailbox forwarding temporarily aliases mailbox backing memory (`dst_mdev->mbase = src_mdev->mbase`); correctness relies on strict locking and serialized use. XDP/program/queue reconfiguration paths stop and reopen the interface, so reopen failures leave the device down.
- Study notes: open path order matters: allocate queue structs -> init HW/NPA/NIX -> register NAPI/IRQs -> setup RSS/VLAN/PTP/QoS -> enable Rx/Tx -> program rx mode. `otx2_select_queue()` shows the precedence chain: HTB QoS first, then PFC VLAN-priority mapping, then normal stack selection.
