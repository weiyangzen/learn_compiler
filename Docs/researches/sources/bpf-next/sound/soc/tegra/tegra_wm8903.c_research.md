# Research: sources/bpf-next/sound/soc/tegra/tegra_wm8903.c

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_wm8903.c`
- Purpose: Tegra machine driver specialization for WM8903-based boards, layered on the generic Tegra machine framework.
- Important symbols: `tegra_wm8903_mclk_rate()` picks `128x` or `256x` sample-rate scaling and enforces at least 6 MHz; `tegra_wm8903_init()` optionally fixes legacy HP-detect polarity handling, runs common machine init, and if no GPIO mic detect exists, creates a mic jack and enables codec-side `wm8903_mic_detect()`; `tegra_wm8903_remove()` disables codec mic detection.
- Dependencies: WM8903 codec API from `../codecs/wm8903.h`, Tegra generic machine probe/init, GPIO polarity query via `gpiod_is_active_low()`.
- Integration role: Supplies card/link/of-match data for multiple legacy and current WM8903 board compatibles, all using `tegra_asoc_machine_probe()`.
- Risks: headphone-detect polarity compatibility logic is intentionally odd and depends on historical DT mistakes; card and link structures are static singletons.
- Study notes: legacy compatibles use `tegra_wm8903_data_legacy` with `hp_jack_gpio_active_low = true`; modern compatible uses the normal data block.
