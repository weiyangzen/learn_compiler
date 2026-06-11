# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_fpe.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_fpe.c`
Purpose: Frame Preemption (802.3br/Qbu) support, including ethtool MM state integration, mPacket transmission/response control, IRQ/status handling, fragment-size programming, and traffic-class to preemptible-queue mapping for GMAC5 and XGMAC3. Important symbols are `struct stmmac_fpe_reg`, `stmmac_fpe_supported()`, `stmmac_fpe_init()`, `dwmac5_fpe_map_preemption_class()`, `dwxgmac3_fpe_map_preemption_class()`, and the exported register descriptor objects `dwmac5_fpe_reg` / `dwxgmac3_fpe_reg`. It depends on `stmmac.h`, `stmmac_fpe.h`, `dwmac4.h`, `dwmac5.h`, and `dwxgmac2.h`; `hwif.c` supplies the right register block through `priv->fpe_cfg.reg`. Risks/study notes: MAC FPE status is clear-on-read and intentionally centralized in `stmmac_fpe_irq_status()`, and mapping validation differs sharply between GMAC5 and XGMAC because of different TC:queue hardware semantics.
