# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-motorcomm.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-motorcomm.c`
- Purpose: PCI glue for Motorcomm YT6801-like GMAC4 devices; it resets the wrapper, reads MAC address patches from eFuse rows, disables OOB WoL for normal DMA interrupt delivery, and configures MSI-X/MSI.
- Integration/risk: depends on PCI BAR0 wrapper registers, eFuse patch encoding (`motorcomm_efuse_patch`), and `stmmac_libpci`; `motorcomm_default_plat_data()` sets AXI/DMA/TSO/GMII defaults while probe maps BAR0, disables ASPM L1, reads MAC from eFuse, and points `res.addr` at `GMAC_OFFSET`. Study notes: eFuse load needs a post-reset sleep, MAC fallback is random if eFuse is empty, and IRQ vector layout is hardcoded around 6 MSI-X vectors.
