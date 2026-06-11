# Research: sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe.h

Source group: `group-002609-3f0059446be0`
Grouped report: `Docs/researches/groups/group-002609-3f0059446be0_research.md`

## `sources/bpf-next/drivers/net/ethernet/oki-semi/pch_gbe/pch_gbe.h`
- Purpose: primary shared header for the PCH GbE driver, defining register layout, descriptor formats, ring/buffer state, statistics, private adapter state, feature constants, and cross-file prototypes.
- Important symbols/configuration: `struct pch_gbe_regs` mirrors MMIO register order; `struct pch_gbe_rx_desc`/`pch_gbe_tx_desc` define DMA descriptors; `struct pch_gbe_tx_ring`/`pch_gbe_rx_ring` and `struct pch_gbe_adapter` are the core runtime objects. Constants cover interrupt bits, flow control modes, WoL flags, RGMII/MII mode bits, and descriptor count ranges.
- Dependencies: pulls in PCI, netdevice, ethtool, MII, vmalloc, and TCP/IP headers; declares interfaces used by `main`, `phy`, `param`, and `ethtool` translation units.
- Integration role: this is the ABI between the driver’s C files; hardware access uses typed `__iomem` pointers into `struct pch_gbe_regs`.
- Risks: dense register/bit macro surface makes misuse easy. Several struct members imply tight lifetime constraints (`ptp_pdev`, ring pointers, DMA pools). Header comments mention `pch_gbe_mac.c` even though implementation is elsewhere, which can mislead code navigation.
- Study notes: start here to understand descriptor ownership, stats accounting fields, and which operations are cross-module versus local helpers.
