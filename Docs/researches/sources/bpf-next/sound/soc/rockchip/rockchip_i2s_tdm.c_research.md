# Research: sources/bpf-next/sound/soc/rockchip/rockchip_i2s_tdm.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s_tdm.c`
- Purpose: Newer Rockchip I2S/TDM controller driver supporting separate TX/RX mclks, TDM slots, path multiplexing, GRF-based clock routing, and reset-assisted synchronized duplex.
- Important symbols: `struct rk_i2s_tdm_dev` holds clocks, resets, regmap, path routing, TRCM mode, frame width, and refcount; `rockchip_i2s_tdm_set_fmt()`, `rockchip_i2s_tdm_hw_params()`, `rockchip_dai_tdm_slot()`, and `rockchip_i2s_tdm_trigger()` are the key DAI ops.
- Dependencies/integration: Uses DT match data for SoC-specific GRF init (`px30`, `rk1808`, `rk3308`, `rk3568`, `rv1126`), optional `rockchip,grf`, reset lines `tx-m`/`rx-m`, `mclk_tx`, `mclk_rx`, `hclk`, and DMA names.
- Synchronization model: When `clk_trcm` requests shared TX/RX clocks, `rockchip_snd_txrxctrl()` maintains a `refcount` and resets both sides together to align LRCK; fallback non-TRCM mode drives TX and RX independently.
- Path routing: `rockchip_i2s_tdm_*_path_prepare()` parses four-entry `rockchip,i2s-tx-route` / `rockchip,i2s-rx-route` arrays and writes per-lane path selectors.
- Risks/study notes: `common_soc_init()` is only meaningful when non-default TRCM is selected and a GRF exists; io-multiplex logic caps combined usable channels at 10; reset sequencing is explicitly described as race-prone but acceptable absent an atomic bulk reset API.
