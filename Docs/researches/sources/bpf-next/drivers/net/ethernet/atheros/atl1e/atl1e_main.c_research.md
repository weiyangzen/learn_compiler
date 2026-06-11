# Research: sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_main.c

Source group: `group-002397-b6a868f6a643`
Grouped report: `Docs/researches/groups/group-002397-b6a868f6a643_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/atl1e/atl1e_main.c`
- Purpose: main Linux netdev/PCI driver for the `atl1e` family. It owns probe/remove, open/close, suspend/resume, interrupt/NAPI handling, ring setup, TX/RX datapaths, link management, and feature toggles.
- Important symbols/configuration:
  - PCI binding: `atl1e_pci_tbl`, `atl1e_probe`, `atl1e_remove`, `module_pci_driver`.
  - Netdev ops: `atl1e_netdev_ops` with `ndo_open`, `ndo_start_xmit`, `ndo_set_rx_mode`, `ndo_set_features`, `ndo_change_mtu`, `ndo_eth_ioctl`, `ndo_tx_timeout`.
  - Lifecycle helpers: `atl1e_up`, `atl1e_down`, `atl1e_reinit_locked`, `atl1e_reset_task`, `atl1e_link_chg_task`.
  - Ring/resource helpers: `atl1e_init_ring_resources`, `atl1e_setup_ring_resources`, `atl1e_configure_des_ring`, `atl1e_clean_tx_ring`, `atl1e_clean_rx_ring`.
  - Datapath: `atl1e_xmit_frame`, `atl1e_tso_csum`, `atl1e_tx_map`, `atl1e_clean_rx_irq`, `atl1e_clean_tx_irq`, `atl1e_clean`.
- Dependencies:
  - Heavy reliance on unseen `atl1e.h` for structure layouts, descriptor formats, flag bits, MMIO macros (`AT_READ_REG`, `AT_WRITE_REG`, etc.), and constants such as `AT_MAX_RECEIVE_QUEUE`.
  - Uses generic kernel subsystems: PCI, DMA API, NAPI, netdevice, MII ioctls, workqueues, timers, VLAN helpers.
  - Calls hardware helpers declared in `atl1e_hw.h`.
- Integration role:
  - Bridges Linux net stack events to hardware programming.
  - Sets up a single coherent DMA block containing TX descriptors, RX pages, and mailbox/write-offset words.
  - Uses interrupt + NAPI split: ISR handles faults/link/status, RX packet draining happens in `atl1e_clean`.
  - Suspend/resume and PCI AER handlers reuse the same reset/up/down path.
- Risks:
  - `atl1e_alloc_queues()` is a no-op placeholder; queue topology is effectively fixed elsewhere.
  - RX is configured for one software queue (`adapter->num_rx_queues = 1`), but descriptor programming loops over `AT_MAX_RECEIVE_QUEUE`; this is intentional only if unused queue metadata is still initialized correctly.
  - TX DMA unwind paths in `atl1e_tx_map()` are delicate and ring-pointer based; error handling is easy to get wrong.
  - `atl1e_clean_rx_irq()` resets the device on sequence mismatch; robust but harsh.
  - MTU change/open paths fully tear down and rebuild hardware state rather than updating incrementally.
- Study notes:
  - Start with `atl1e_probe -> atl1e_sw_init -> atl1e_open -> atl1e_up -> atl1e_configure`.
  - For RX, track `rx_page_desc[].rx_using`, `read_offset`, and hardware-updated `write_offset_addr`.
  - For TX, understand the split between descriptor template preparation (`atl1e_tso_csum`) and DMA fragment expansion (`atl1e_tx_map`).
