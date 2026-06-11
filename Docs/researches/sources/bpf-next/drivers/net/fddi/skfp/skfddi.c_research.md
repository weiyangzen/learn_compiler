# Research: sources/bpf-next/drivers/net/fddi/skfp/skfddi.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/skfddi.c`
- Purpose: PCI/netdev glue for the SysKonnect FDDI adapter. It owns probe/remove, netdevice ops, IRQ entry, TX/RX skb handling, DMA mapping, and the OS-facing callbacks required by the legacy SysKonnect hardware/SMT module.
- Important symbols/config: `VERSION`, `boot_msg`, `skfddi_pci_tbl`, `skfp_netdev_ops`, `skfp_init_one`, `skfp_open/close`, `skfp_interrupt`, `skfp_send_pkt`, `send_queued_packets`, `ResetAdapter`, and the exported `mac_drv_*`/`dma_*` hooks consumed by the hardware module. `MEM_MAPPED_IO`, `DUMPPACKETS`, `DRIVERDEBUG`, `ESS` alter behavior.
- Dependencies: Linux PCI/netdev/DMA APIs plus many opaque hardware-module entry points (`mac_drv_init`, `hwm_tx_init`, `fddi_isr`, `init_smt`, `smt_online`, etc.) and register macros from `h/*`.
- Integration role: This is the top-level runtime bridge between the kernel networking stack and the proprietary/legacy FDDI hardware module. It allocates coherent memory for descriptors/shared state, translates skbs to DMA, delivers received frames to the stack, and routes adapter events into SMT reset/state flows.
- Risks:
  - `smc->os.pdev = *pdev;` copies a full `struct pci_dev` by value and later uses `&smc->os.pdev.dev` for DMA APIs; that is an unusual and likely fragile ownership model.
  - `skfp_ctl_get_stats()` returns `MacStat` cast to `struct net_device_stats *` and even writes placeholder `port_bs_flag` values; the large real stats path is disabled with `#if 0`.
  - TX/RX DMA paths do not check mapping failures.
  - `skfp_ctl_set_mac_address()` does not validate the new address itself; it assumes callers provide a valid unicast FDDI address.
  - `CheckSourceAddress()` does byte-wise tests with odd integer casts/indexing and is easy to misread or misuse.
- Study notes: Trace lifecycle as `skfp_init_one -> skfp_driver_init -> skfp_open -> init_smt/smt_online`; then follow interrupt-driven callbacks into `llc_restart_tx`, `mac_drv_tx_complete`, `mac_drv_rx_complete`, and reset requests via `drv_reset_indication`.
