# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_est.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_est.c`
Purpose: EST (802.1Qbv / scheduled traffic) programming and interrupt handling for GMAC5/XGMAC-class hardware. Important symbols are `dwmac510_est_ops`, `est_write()` for indirect GCL/GCR register writes, and `est_irq_status()` for translating hardware EST faults into `stmmac_extra_stats` and log messages. It depends on `stmmac.h` and `stmmac_est.h`; `hwif.c` wires it into supported hardware entries. Risks/study notes: all configuration is indirect and busy-bit polled, `ptp_rate` must be valid for PTOV calculation, and interrupt handling is strongly hardware-format-dependent between GMAC and XGMAC.
