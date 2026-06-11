# Research: sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_main.c

Source group: `group-002674-12617b4e11ea`
Grouped report: `Docs/researches/groups/group-002674-12617b4e11ea_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/ngbe/ngbe_main.c`
- Main PF driver for 1GbE NGBE devices: PCI probe/remove/PM, netdev ops, interrupt handling, queue/resource lifecycle, phylink integration, WoL, and SR-IOV hookup.
- Important symbols: `ngbe_probe`, `ngbe_open/close`, `ngbe_up/down`, `ngbe_setup_tc`, `ngbe_irq_enable`, `ngbe_request_msix_irqs`, `ngbe_service_task`, and PCI driver field `.sriov_configure = wx_pci_sriov_configure`.
- Depends heavily on `libwx` for generic queue, mailbox, PTP, ethtool, RSS, interrupt scheme, and SR-IOV support; chip-specific pieces are reset/PHY/interrupt masks from NGBE headers.
- Risks/study notes: interrupt topology changes when `WX_FLAG_IRQ_VECTOR_SHARED` is set for 7 VFs; shutdown/suspend paths reconfigure WoL registers directly; SR-IOV enable is exposed through PCI core but actual VF mailbox work is in libwx.
