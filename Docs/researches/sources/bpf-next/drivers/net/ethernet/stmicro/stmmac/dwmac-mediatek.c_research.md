# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-mediatek.c

Source group: `group-002653-3112ab2d559b`
Grouped report: `Docs/researches/groups/group-002653-3112ab2d559b_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-mediatek.c`
- Purpose: MediaTek SoC glue with variant tables for MT2712 and MT8195; it parses per-board delay/inversion properties, converts picoseconds to hardware stages, programs interface/delay registers, and manages bulk clocks plus optional RMII internal clock.
- Integration/risk: depends on `mediatek,pericfg`, delay DT properties (`mediatek,tx-delay-ps`, `...rx-delay-ps`, inversion flags, RMII clock-source flags), and variant clock lists; probe sets resume/clks_config hooks, DMA width, WoL policy, safety features, and queue TBS defaults. Biggest study note: `mediatek_dwmac_common_data()` and `mediatek_dwmac_init()` return `int` but probe ignores both results, so allocation/interface-setup failures can be lost.
