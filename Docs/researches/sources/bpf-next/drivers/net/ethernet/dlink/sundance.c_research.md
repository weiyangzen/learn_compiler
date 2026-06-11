# Research: sources/bpf-next/drivers/net/ethernet/dlink/sundance.c

Source group: `group-002445-99b2d084d476`
Grouped report: `Docs/researches/groups/group-002445-99b2d084d476_research.md`

## `sources/bpf-next/drivers/net/ethernet/dlink/sundance.c`
- Purpose: full PCI Ethernet driver for Sundance ST201/Alta and related fast Ethernet adapters; appears to be an older sibling/reference design for `dl2k`.
- Important symbols/config:
  - Module params: `debug`, `rx_copybreak`, `media[]`, `flowctrl`.
  - Fixed ring sizes: `TX_RING_SIZE 32`, `RX_RING_SIZE 64`, `RX_BUDGET 32`.
  - Device tables: `sundance_pci_tbl`, `pci_id_tbl`.
  - Core paths: `sundance_probe1()`, `netdev_open()`, `start_tx()`, `intr_handler()`, `rx_poll()`, `tx_poll()`, `netdev_close()`.
  - MII/EEPROM helpers: `eeprom_read()`, `mdio_read()`, `mdio_write()`, `mdio_wait_link()`.
  - Queue/tasklet state lives in `struct netdev_private`.
- Dependencies: Linux PCI, DMA, netdev, skbuff, tasklet, timer, ethtool, MII helper APIs. Uses direct register definitions local to this file rather than a separate header.
- Integration role: binds specific Sundance/D-Link/IC+ PCI IDs, allocates DMA rings, exposes generic MII ioctl/ethtool support, and manages RX/TX with tasklets instead of fully inline interrupt processing.
- Risks:
  - Heavy reliance on tasklets and legacy MII helpers marks old driver architecture; modernization expectations differ from newer NAPI/phylib drivers.
  - TX reclaim uses hardware frame-id heuristics and revision-specific branches; this is correctness-sensitive and hardware-specific.
  - Probe registers the netdev before PHY discovery/config override completes, then unregisters on failure; valid but slightly awkward lifecycle.
  - Uses many ad hoc magic values in reset/flow-control/debug paths.
- Study notes: compare this file to `dl2k.c` to see lineage. Key conceptual differences are 32-bit descriptors, tasklet-based deferred RX/TX processing, and stronger use of `mii_if_info`/generic MII helpers.
