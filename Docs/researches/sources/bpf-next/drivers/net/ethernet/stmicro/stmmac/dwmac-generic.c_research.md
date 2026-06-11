# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-generic.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-generic.c`
Purpose: fallback/generic platform glue for DWMAC instances that do not need SoC-specific setup. Important symbols: `dwmac_generic_probe()` chooses DT-based config when `of_node` exists, otherwise uses platform data and fills default multicast/unicast filter sizes. Dependencies/integration: relies entirely on generic stmmac platform helpers and forwards to `devm_stmmac_pltfr_probe()`. Study notes/risk: this file is intentionally thin; any hardware needing clocks/resets/syscon programming must use a more specific glue driver instead.
