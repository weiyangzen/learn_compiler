# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/mmc_core.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/mmc_core.c`
Purpose: concrete MMC implementations for legacy DWMAC and XGMAC, handling counter control, interrupt masking, and bulk reads of MAC statistics into `struct stmmac_counters`. Important symbols are `dwmac_mmc_ops`, `dwxgmac_mmc_ops`, the many register offsets, and `dwxgmac_read_mmc_reg()` for 64-bit XGMAC counters. Dependencies are `hwif.h` and `mmc.h`; integration role is feeding ethtool/MM/FPE stats and any runtime accounting that uses `priv->mmc`. Risks/study notes: counters are accumulated because hardware may reset-on-read, XGMAC values are clamped into 32-bit destination fields, and there is a visible duplicate read of `MMC_XGMAC_RX_CRC_ERR` into `mmc_rx_crc_error`, which is a likely bug or at least worth verifying against hardware docs.
