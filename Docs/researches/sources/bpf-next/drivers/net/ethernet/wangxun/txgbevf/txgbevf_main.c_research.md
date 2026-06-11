# Research: sources/bpf-next/drivers/net/ethernet/wangxun/txgbevf/txgbevf_main.c

Source group: `group-002675-c6eac9e35df6`
Grouped report: `Docs/researches/groups/group-002675-c6eac9e35df6_research.md`

## `sources/bpf-next/drivers/net/ethernet/wangxun/txgbevf/txgbevf_main.c`
Purpose: PCI probe/remove and software initialization for the WangXun VF driver.

Important symbols/configuration:
- `txgbevf_pci_tbl` enumerates supported VF device IDs across SP/WX1820/AML families.
- `txgbevf_netdev_ops` delegates most behavior to shared VF helpers: `wxvf_open`, `wxvf_close`, `wx_xmit_frame`, `wx_set_mac_vf`.
- `txgbevf_set_num_queues()` asks the PF over mailbox for traffic-class/queue config, then derives RSS queue counts with API-version gating.
- `txgbevf_sw_init()` performs shared `wx` init, mailbox init, hardware reset/init, API negotiation, MAC-address setup, queue/ring defaults, and feature flags.

Dependencies:
- Heavy reliance on `libwx`: mailbox, VF reset/init, interrupt scheme, service task/timer, ethtool ops, firmware version query.
- PCI core, netdev APIs, DMA mapping APIs.

Integration role:
- Acts as the VF-specific thin layer over a generic `wx` VF framework.
- `txgbevf_probe()` allocates a `struct wx`-backed netdev, maps BAR0 and BAR4, runs VF init, enables interrupts/service work, and registers the netdev.

Risks:
- Error unwinds free raw allocations from shared init (`vfinfo`, `rss_key`, `mac_table`) manually; future ownership changes in `libwx` could break this path.
- Queue count logic depends on PF mailbox response and `vf_api >= wx_mbox_api_13`; older API behavior silently caps queue usage.
- `eth_hw_addr_set(netdev, wx->mac.perm_addr); ether_addr_copy(netdev->perm_addr, wx->mac.addr);` is slightly non-obvious and worth rechecking when touching MAC initialization.

Study notes:
- This file is mostly integration glue; deeper VF behavior is in the shared `wxvf_*` and `wx_*` helpers not shown here.
