# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_libpci.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_libpci.c`
Purpose: small PCI helper library for platform suspend/resume integration. Important symbols are exported GPL functions `stmmac_pci_plat_suspend()` and `stmmac_pci_plat_resume()`, which wrap standard PCI state save/disable/wake and restore/enable/master flows. It depends only on Linux PCI/device headers and the matching local header; integration is via platform callback hooks elsewhere, not shown here. Risks/study notes: it does not use `bsp_priv`, so callers must ensure any board-specific sequencing is handled outside this helper.
