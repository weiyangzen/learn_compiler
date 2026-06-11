# Research: sources/bpf-next/sound/soc/rockchip/rockchip_pdm.c

Source group: `group-004381-d56ed836ea77`
Grouped report: `Docs/researches/groups/group-004381-d56ed836ea77_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_pdm.c`
- Purpose: Rockchip PDM capture controller driver with sample-rate-dependent clock programming, decimation/filter setup, DMAengine capture, and version-specific behavior.
- Important symbols: `struct rk_pdm_dev` stores clocks/regmap/reset/version; helper tables `clkref[]` and `ds_ratio[]` drive `get_pdm_clk()` and `get_pdm_ds_ratio()`; `rockchip_pdm_hw_params()` configures clocks, filters, sample width, path enables, and DMA level.
- Dependencies/integration: Requires `pdm_clk`, `pdm_hclk`, MMIO resource, and for RK3308-like variants a `"pdm-m"` reset; runtime PM and generic DMAengine PCM are used.
- Version handling: DT match data selects `RK_PDM_RK3229`, `RK_PDM_RK3308`, or `RK_PDM_RV1126`; newer variants program fractional divider fields and may reset the block if divider settings change.
- Path mapping: Optional `rockchip,path-map` rewires four PDM input paths into hardware lanes via `PDM_CLK_CTRL`.
- Risks/study notes: Playback path is effectively unsupported (`hw_params()` returns early for playback, DAI only advertises capture); `rockchip_pdm_remove()` unconditionally disables both clocks after possibly calling runtime suspend, which deserves care when auditing balance.
