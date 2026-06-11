# Research: sources/bpf-next/drivers/net/ethernet/renesas/ravb.h

Source group: `group-002632-43f18eb6d292`
Grouped report: `Docs/researches/groups/group-002632-43f18eb6d292_research.md`

## `sources/bpf-next/drivers/net/ethernet/renesas/ravb.h`
- Purpose: shared hardware ABI/header for the Renesas AVB/GbE driver family.
- Important symbols: large `enum ravb_reg` register map; per-register bit enums (`CCC_BIT`, `CSR_BIT`, `ECMR_BIT`, etc.); descriptor layouts `ravb_desc`, `ravb_rx_desc`, `ravb_ex_rx_desc`, `ravb_tx_desc`; queue IDs `RAVB_BE`/`RAVB_NC`; driver state structs `ravb_ptp`, `ravb_hw_info`, `ravb_rx_buffer`, `ravb_private`; MMIO helpers `ravb_read()`/`ravb_write()`.
- Dependencies/configuration: includes MDIO bitbang, PHY, PTP, page-pool, platform-device, and netdev types. `ravb_hw_info` is the main hardware-variant abstraction, carrying function pointers, feature masks, descriptor sizes, queue topology, and many per-generation capability flags.
- Integration role: forms the contract between `ravb_main.c` and `ravb_ptp.c`, and between generic code and SoC-specific behavior tables.
- Risks/study notes: descriptor and register definitions are ABI-sensitive and generation-specific; comments explicitly mark many fields as “R-Car Gen3 only” or “RZ/G2L only”. The file is the best starting point for understanding how one driver binary supports several MAC/DMA variants.
