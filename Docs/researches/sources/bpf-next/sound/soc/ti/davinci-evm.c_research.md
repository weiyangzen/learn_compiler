# Research: sources/bpf-next/sound/soc/ti/davinci-evm.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/ti/davinci-evm.c`
- Purpose: Machine driver for TI DaVinci EVM boards using TLV320AIC3X over McASP.
- Important symbols: `evm_startup()` / `evm_shutdown()` gate optional `mclk`; `evm_hw_params()` programs both codec and CPU sysclk to `drvdata->sysclk`; `evm_aic3x_init()` adds widgets/routes and optionally parses DT routing; `davinci_evm_probe()` fills a placeholder DAI link from DT phandles and clock properties.
- Dependencies: ASoC card/link APIs, DT properties `ti,audio-codec`, `ti,mcasp-controller`, `ti,model`, `ti,codec-clock-rate`, optional `mclk`.
- Integration role: Binds `"ti,da830-evm-audio"` and turns a generic static card template into a DT-specific single-link card.
- Risks: `evm_soc_card` and matched `snd_soc_dai_link` are static globals mutated during probe; only one compatible is listed here; error paths manually `of_node_put()` and clear DAI link nodes.
- Study notes: if `ti,codec-clock-rate` is absent, probe requires a real `mclk`; if both exist, it attempts `clk_set_rate()` and warns if the achieved rate differs.
