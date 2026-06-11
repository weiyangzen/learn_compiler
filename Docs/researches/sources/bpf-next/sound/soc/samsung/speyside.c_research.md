# Research: sources/bpf-next/sound/soc/samsung/speyside.c

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/samsung/speyside.c`
- Purpose: ASoC machine driver for the Speyside board, wiring Samsung I2S, a WM0010 DSP path, WM8996 main codec, WM9081 aux amp, and WM1250 baseband into one `snd_soc_card`.
- Key symbols: `MCLK_AUDIO_RATE` is fixed at `512 * 48000`; `speyside_set_bias_level()`/`_post()` switch WM8996 between 32.768 kHz standby and FLL-driven audio clocking; `speyside_get_micbias()` and `speyside_set_polarity()` select MICB1 vs MICB2 based on jack polarity.
- Dependencies/integration: relies on codec APIs from `wm8996.h`/`wm9081.h`, DAPM widgets/routes for headset/speaker/mics, GPIO lookup-table plumbing for `"hp-sel"`, and three DAI links (`CPU-DSP`, `DSP-CODEC`, `Baseband`).
- Risks/study notes: global jack state (`speyside_hpsel_gpio`, `speyside_jack_polarity`, `speyside_headset`) assumes one card instance; bias callbacks hardcode `dai_link[1]` as WM8996; board-file-era GPIO mapping is brittle and documented as depending on fixed offsets.
