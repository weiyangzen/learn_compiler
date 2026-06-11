# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxlgmac2.h

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxlgmac2.h`
Purpose: minimal XLGMAC2-specific register definitions layered on top of XGMAC support, mainly link-speed select encodings and a different RX queue enable register offset. Important symbols are `XLGMAC_CONFIG_SS_*` and `XLGMAC_RXQ_ENABLE_CTRL0`. It is consumed only by the XLGMAC branch in `dwxgmac2_core.c` setup/ops. Risks/study notes: this file is intentionally small; most XLGMAC behavior reuses XGMAC code, so mismatches here can silently misprogram high-speed link modes.
