# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pci.c

Source group: `group-002657-75d50c53d59c`
Grouped report: `Docs/researches/groups/group-002657-75d50c53d59c_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_pci.c`
- Purpose: PCI transport glue for `stmmac`, turning matched PCI devices into `plat_stmmacenet_data` plus `stmmac_resources`, then handing off to core probe/remove.
- Important symbols: `struct stmmac_pci_info` abstracts per-device setup; `common_default_data()`, `stmmac_default_data()`, and `snps_gmac5_default_data()` populate platform defaults for older GMAC and GMAC5-class hardware.
- Configuration details: defaults include GMII PHY mode, DMA PBL settings, store-and-forward DMA, PMT, TSO, queue counts/schedulers, and AXI burst/OSR limits for GMAC5.
- Dependencies: Linux PCI managed APIs (`pcim_enable_device`, `pcim_iomap_region`), devm allocation, and core entry points like `stmmac_plat_dat_alloc()`, `stmmac_dvr_probe()`, `stmmac_pci_plat_suspend/resume`.
- Integration role: `stmmac_id_table` binds PCI IDs to setup profiles through `driver_data`; probe maps the first non-empty BAR, assigns IRQs, enables safety features, and passes everything to the common driver.
- Risks: BAR selection is “first non-zero BAR wins”, which assumes register layout is discoverable that way; probe hardcodes several queue/safety defaults and bus/PHY parameters, so board-specific quirks must be handled elsewhere.
