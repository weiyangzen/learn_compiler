# Research: sources/bpf-next/drivers/net/ethernet/atheros/alx/main.c

Source group: `group-002395-eb3be5e59b59`
Grouped report: `Docs/researches/groups/group-002395-eb3be5e59b59_research.md`

## `sources/bpf-next/drivers/net/ethernet/atheros/alx/main.c`
- Purpose: PCIe ALX netdev core handling probe/remove, IRQ model selection, ring/NAPI lifecycle, TX/RX data path, MDIO ioctl plumbing, PM, and PCI error recovery.
- Important symbols: `alx_probe()`, `__alx_open()`, `__alx_stop()`, `alx_activate()`, `alx_reinit()`, `alx_poll()`, IRQ handlers for legacy/MSI/MSI-X, `alx_start_xmit()`, `alx_check_link()`, `alx_pci_tbl`, and PM/error-handler callbacks.
- Dependencies: PCI/MSI/MSI-X, DMA coherent allocation, NAPI, generic MDIO (`mdio_if_info`), and the hardware helper layer in `hw.c`.
- Integration role: chooses interrupt mode, allocates a single coherent descriptor block constrained to one 4G physical range, wires multiple TX queues plus one RX queue into NAPI contexts, exposes PHY access through `mdio_if_info`, and delegates chip programming and resets to `hw.c`.
- Risks: RX processing assumes each packet consumes exactly one RFD (`RRD_NOR == 1`), and schedules a full reset otherwise; fallback from MSI-X to MSI/INTx rewrites queue/NAPI/ring resources, so IRQ bugs need end-to-end tracing through the fallback path; resume resets the PHY before checking `netif_running`, which is only safe because the device remains fully owned and mapped.
- Study notes: TX offload path uses an extra first descriptor for IPv6 TSOv2; `alx_fix_features()` disables TSO/TSO6 above `ALX_MAX_TSO_PKT_SIZE`; link handling re-enables PHY interrupts in software after clearing PHY internal status, rather than leaving them continuously armed.
