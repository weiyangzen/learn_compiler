# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ethtool.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_ethtool.c`
Purpose: ethtool interface implementation for driver info, registers, rings, pause, WOL, EEE, per-queue/global stats, coalescing, RSS indirection/key management, channels, timestamp capabilities, and MM/FPE reporting. Important symbols are the stats descriptor tables (`stmmac_gstrings_stats`, `stmmac_mmc`, queue stat name arrays) and the exported `stmmac_set_ethtool_ops()`. Dependencies are broad: `stmmac.h`, `stmmac_fpe.h`, DMA headers, `dwxgmac2.h`, phylink, and PTP APIs; it integrates many callback layers (`hwif.h` ops, MMC, safety stats, selftests). Risks/study notes: stats length/string/data ordering must stay consistent, register dump sizing depends on core type, and several values are aggregated from per-CPU/per-queue counters with retry loops, so layout changes in stats structs are delicate.
