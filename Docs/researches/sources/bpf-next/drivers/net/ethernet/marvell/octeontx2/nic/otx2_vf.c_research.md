# Research: sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_vf.c

Source group: `group-002542-0d28d597c304`
Grouped report: `Docs/researches/groups/group-002542-0d28d597c304_research.md`

## `sources/bpf-next/drivers/net/ethernet/marvell/octeontx2/nic/otx2_vf.c`
- Purpose: PCI VF driver entrypoint, mailbox interrupt/work handling, device probe/remove, netdevice ops, and feature wiring for the virtual-function NIC.
- Important symbols: `otx2vf_vfaf_mbox_*()` handle PF/AF mailbox down/up channels; `otx2vf_probe()` performs resource attach, IRQ setup, PTP/IPsec/TC/devlink init; `otx2vf_xmit()` is the VF TX ndo that hands packets to `otx2_sq_append_skb()`.
- Dependencies: common OTX2 helpers, PTP, CN10K/IPsec support, PCI/MSI-X, Linux netdev ops.
- Integration role: binds the generic OcteonTX2 control/data path into a VF-specific PCI driver with mailbox-based management.
- Risks: probe has a long staged init path with many rollback labels; ordering mistakes here can leak interrupts/workqueues/resources. Mailbox handling trusts message IDs/signatures and multiplexes both response and notification channels.
- Study notes: use `otx2vf_probe()` as the top-level map of subsystem dependencies; it shows when TC, QoS, devlink, PTP, IPsec, and AF_XDP become available.
