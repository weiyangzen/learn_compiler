# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_hwtstamp.c

Source group: `group-002655-c16116659d24`
Grouped report: `Docs/researches/groups/group-002655-c16116659d24_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/stmmac_hwtstamp.c`
Purpose: generic STMMAC hardware timestamp/PTP operations, including timestamp config bits, sub-second increment calculation, addend/system-time init and adjustment, snapshot/PTP event handling, and ingress/egress latency correction. Important symbols are the two ops objects `stmmac_ptp` and `dwmac1000_ptp`, and the helpers `config_sub_second_increment()`, `init_systime()`, `config_addend()`, `adjust_systime()`, `get_systime()`, and `timestamp_interrupt()`. It depends on `common.h`, `stmmac_ptp.h`, `dwmac4.h`, and `stmmac.h`; `hwif.c` copies one of these ops tables into `priv->ptp_clock_ops`. Risks/study notes: code mixes atomic polling with register semantics, timestamp interrupt handling depends on platform flags for internal vs external snapshot mode, and latency correction uses hardware-format-specific scaling that should be cross-checked against the target SoC manual.
