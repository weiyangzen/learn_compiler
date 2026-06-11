# Research: sources/bpf-next/sound/soc/kirkwood/armada-370-db.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/kirkwood/armada-370-db.c`
Purpose: simple board-specific machine driver wiring Armada 370 DB to an analog CS42L51 path plus SPDIF in/out.

Important symbols/configuration: `a370db_hw_params()` selects codec MCLK based on sample rate; `a370db_dai[]` defines three links (`CS42L51`, `S/PDIF out`, `S/PDIF in`); `a370db` card provides DAPM widgets/routes. Probe resolves DT phandles `marvell,audio-controller` and `marvell,audio-codec`.

Dependencies/integration: depends on the Kirkwood CPU DAI names (`i2s`, `spdif`) and CS42L51/DIT/DIR codec DAIs. It registers as a standard ASoC card via DT compatible `marvell,a370db-audio`.

Risks/study notes: DAPM routes include `AIN1L` twice, which looks like a likely typo where one route may have intended `AIN1R`. Clock selection only handles 44.1/48/96 kHz explicitly and defaults unknown rates to 44.1 kHz-family MCLK.
