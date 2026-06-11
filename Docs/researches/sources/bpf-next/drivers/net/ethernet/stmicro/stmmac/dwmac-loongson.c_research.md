# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-loongson.c`
- Purpose: PCI glue for Loongson GMAC/GNET with custom interrupt layout and optional multi-channel DMA; `loongson_default_data()` sets queue counts/PBL/rates, `loongson_dwmac_setup()` restores a standard Synopsys ID and swaps in Loongson-specific DMA ops, and `loongson_dwmac_dma_interrupt()` decodes the custom CSR5 bit layout.
- Integration/risk: depends on PCI IDs, optional DT/ACPI IRQ and PHY-mode data, and `stmmac_libpci` helpers; probe builds `plat_stmmacenet_data`, optional per-queue MSI vectors, and platform suspend/resume hooks. Study the multi-channel branches first: checksum is disabled on nonzero TX queues for V1, MSI allocation failure silently falls back to shared IRQs, and reset may take up to 2 seconds.
