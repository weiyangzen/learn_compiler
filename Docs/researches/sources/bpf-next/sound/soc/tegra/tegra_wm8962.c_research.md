# Research: sources/bpf-next/sound/soc/tegra/tegra_wm8962.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_wm8962.c`
- Purpose: Tegra machine driver specialization for WM8962-based boards.
- Important symbols: `tegra_wm8962_mclk_rate()` chooses fixed 12.288/11.2896/12 MHz MCLK buckets by sample-rate family; `tegra_wm8962_init()` runs generic Tegra jack/GPIO setup, optionally creates a codec-driven mic jack via `wm8962_mic_detect()`, and forces `MICBIAS`; `tegra_wm8962_remove()` disables mic detection.
- Dependencies: WM8962 codec API, Tegra generic machine layer.
- Integration role: Thin board wrapper around `tegra_asoc_machine_probe()` for `"nvidia,tegra-audio-wm8962"`.
- Risks: same static-card singleton pattern as other Tegra machine files; unsupported sample rates fall back to 12 MHz rather than erroring.
- Study notes: unlike WM8903, there is no legacy GPIO-polarity compatibility path.
