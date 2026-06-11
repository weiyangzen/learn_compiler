# Research: sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-eic7700.c

Source group: `group-002652-8120a4ad1868`
Grouped report: `Docs/researches/groups/group-002652-8120a4ad1868_research.md`

## `sources/bpf-next/drivers/net/ethernet/stmicro/stmmac/dwmac-eic7700.c`
Purpose: Eswin EIC7700-specific stmmac glue driver that configures syscon-controlled PHY mode, low-power request, TX/RX delays, and optional bulk clocks. Important symbols: `eic7700_clks_config`, init/exit/suspend/resume BSP callbacks, and probe-time parsing of `eswin,hsp-sp-csr` indexed arguments plus mandatory `rx-internal-delay-ps` and `tx-internal-delay-ps`. Dependencies/integration: wraps generic DT-based stmmac config, then populates `plat_dat` with clocks, TX clock rate helper, and PM callbacks before `devm_stmmac_pltfr_probe()`. Risks/study notes: delay values are required and quantized to `0.1 ns` units with saturation at `0x7F`; probe writes directly to syscon offsets supplied by DT indices, so DT correctness is critical.
