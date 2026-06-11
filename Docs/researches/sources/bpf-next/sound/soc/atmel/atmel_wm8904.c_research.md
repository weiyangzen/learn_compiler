# Research: sources/bpf-next/sound/soc/atmel/atmel_wm8904.c

Source group: `group-004266-70c8fb847ec7`
Grouped report: `Docs/researches/groups/group-004266-70c8fb847ec7_research.md`

## `sources/bpf-next/sound/soc/atmel/atmel_wm8904.c`
Purpose: board-level machine driver pairing an Atmel SSC controller with a WM8904 codec. Important symbols are the DAPM widgets, `atmel_asoc_wm8904_hw_params()` which drives the codec FLL from `32768 Hz` to `256 * fs`, the single DAI link configured for I2S/NB_NF/CBP_CFP, and DT parsing of model/routing/SSC/codec phandles; it integrates by calling `atmel_ssc_set_audio()` before registering the card. Risks/study notes: the card and dai_link are global statics, and remove uses `platform_get_drvdata()` even probe never sets it explicitly, so lifecycle assumptions should be checked before refactoring.
