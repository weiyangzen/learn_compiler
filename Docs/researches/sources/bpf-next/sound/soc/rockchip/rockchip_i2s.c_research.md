# Research: sources/bpf-next/sound/soc/rockchip/rockchip_i2s.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_i2s.c`
- Purpose: Main Rockchip I2S controller driver with regmap-backed register access, DMAengine PCM hookup, runtime PM, and optional GRF/pinctrl integration.
- Important symbols: `struct rk_i2s_dev` stores clocks, regmaps, DMA data, tx/rx coordination flags, and optional pinctrl states; `rockchip_i2s_set_fmt()`, `rockchip_i2s_hw_params()`, and `rockchip_i2s_trigger()` implement DAI behavior.
- Dependencies/integration: Requires `i2s_hclk`, `i2s_clk`, MMIO resource, dma-names in DT, and optionally `rockchip,grf` for IO-direction programming plus `bclk_on`/`bclk_off` pinctrl states; registers generic DMAengine PCM.
- Transfer control: `rockchip_snd_txctrl()`/`rockchip_snd_rxctrl()` intentionally start both TX and RX state machines together and only clear FIFOs when both sides are stopped.
- Configuration behavior: DAI capabilities are built dynamically in `rockchip_i2s_init_dai()` from DT dma-names and optional `rockchip,playback-channels` / `rockchip,capture-channels`.
- Risks/study notes: `pm_runtime_get_sync()` return in `set_fmt()` is not checked before register writes; symmetric-rate handling flips `I2S_CKR_TRCM` based on both DAI and link flags; GRF channel-direction programming is derived from TX channel count only.
