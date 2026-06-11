# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/mmc.h

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/mmc.h`
Purpose: declarations for MAC Management Counters, including control bits, register block base offsets for GMAC/GMAC4/XGMAC, the `struct stmmac_counters` storage layout, and exported MMC ops objects. Important symbols are `MMC_GMAC4_OFFSET`, `MMC_GMAC3_X_OFFSET`, `MMC_XGMAC_OFFSET`, and the large counter struct that ethtool later exposes. It integrates with `mmc_core.c`, `hwif.c`, and `stmmac_ethtool.c`. Risks/study notes: `struct stmmac_counters` layout is user-visible through ethtool string tables and stats copying, so additions/reordering ripple into stats export code.
