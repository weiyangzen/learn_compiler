# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_core.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwxgmac2_core.c`
Purpose: XGMAC/XLGMAC MAC-side implementation of `struct stmmac_ops`, covering core init, queue routing/priorities, flow control, multicast/unicast filtering, RSS, RX parser programming, safety feature handling, PTP TX timestamp fetch, PPS, L3/L4 filters, ARP offload, and setup for XGMAC2 vs XLGMAC2. Key symbols are the two ops tables (`dwxgmac210_ops`, `dwxlgmac2_ops`) and setup helpers (`dwxgmac2_setup`, `dwxlgmac2_setup`) that populate link capability encodings, MDIO register layout, and VLAN count. Dependencies are `stmmac.h`, `stmmac_fpe.h`, `stmmac_ptp.h`, `stmmac_vlan.h`, `dwxgmac2.h`, and `dwxlgmac2.h`; this file is the glue between generic STMMAC code and the XGMAC register model selected in `hwif.c`. Risks/study notes: several paths rely on read/modify/write against clear-on-read or busy-bit hardware (`readl_poll_timeout`), RSS/filter programming assumes correct queue/table sizes, and `dwxgmac3_log_error()` does indexed counter updates via raw pointer arithmetic into `stmmac_safety_stats`, so structure layout stability matters.
