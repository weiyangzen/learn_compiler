# Research: sources/bpf-next/sound/soc/tegra/tegra_asoc_machine.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_asoc_machine.c`
- Purpose: Generic Tegra machine-driver framework plus a large table of board/codec-specific single-link sound cards.
- Important symbols: `tegra_asoc_machine_init()` creates GPIO-backed headphone/headset/mic jacks; `tegra_machine_hw_params()` selects PLLA/base clocks by sample-rate family and programs codec MCLK via `snd_soc_dai_set_sysclk()`; `tegra_asoc_machine_probe()` parses DT phandles, optional GPIOs, routing, clocks, and card capabilities from `tegra_asoc_data`.
- Dependencies: ASoC card/DAPM/jack APIs, GPIO consumer API, common Tegra machine metadata from `tegra_asoc_machine.h`, DT properties like `nvidia,audio-codec`, `nvidia,i2s-controller`, `nvidia,ac97-controller`, `nvidia,audio-routing`, `nvidia,model`.
- Integration role: Central reusable machine layer for many Tegra boards/codecs. Codec-specific blocks at the bottom provide `snd_soc_dai_link`, `snd_soc_card`, `tegra_asoc_data`, and `of_match` entries while sharing the same probe path.
- Risks: card objects and DAI links are file-static and reused per compatible, so this code assumes one instance per template; `hp_jack_gpio_active_low` exists but generic init does not use it; legacy DT clock-parent fixup mutates clock topology at runtime.
- Study notes: sample-rate handling splits into 44.1k-family vs 48k-family with SoC-dependent PLLA base clocks. Some cards add common controls/widgets/ops; others override `.init` for codec-specific behavior like forcing mic bias.
