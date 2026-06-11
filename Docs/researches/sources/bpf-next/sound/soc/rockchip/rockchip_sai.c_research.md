# Research: sources/bpf-next/sound/soc/rockchip/rockchip_sai.c

Source group: `group-004382-9736b41d1cac`
Grouped report: `Docs/researches/groups/group-004382-9736b41d1cac_research.md`

## `sources/bpf-next/sound/soc/rockchip/rockchip_sai.c`
Purpose: full ASoC CPU DAI driver for Rockchip SAI, covering clocking, DMA, path routing, PM, IRQ/xrun handling, and mixer controls. Key symbols: `struct rk_sai_dev`, `rockchip_sai_set_fmt()`, `rockchip_sai_hw_params()`, `rockchip_sai_prepare()/trigger()`, `rockchip_sai_probe()`, and the `xfer_lock`-guarded clock/transfer helpers. Dependencies/integration: Linux `regmap`, runtime PM, reset/clk APIs, DMAengine PCM, OF properties (`dma-names`, `rockchip,sai-{tx,rx}-route`), and register macros from `rockchip_sai.h`; exposes one DAI plus ALSA controls for mono/loopback/path/wait-time. Risks/study notes: heavy sequencing sensitivity around `SAI_XFER`/idle polling and PM state; master/slave behavior changes by `SAI_VERSION`; non-TDM lane calculation can reject channel counts; some paths recover by full controller reset on clear timeout.
