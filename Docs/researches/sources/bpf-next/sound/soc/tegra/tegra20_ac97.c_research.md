# Research: sources/bpf-next/sound/soc/tegra/tegra20_ac97.c

Source group: `group-004396-0a8d135210eb`
Grouped report: `Docs/researches/groups/group-004396-0a8d135210eb_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra20_ac97.c`
- Purpose: Tegra20 AC’97 controller/PCM driver with custom AC’97 bus ops, DMA setup, GPIO-based cold/warm reset handling, and basic playback/capture trigger control.
- Key symbols/config: Global `workdata` backs the `snd_ac97_bus_ops` callbacks because the legacy AC’97 API only allows one live codec; read/write/reset helpers poll controller status/CMD bits; probe acquires reset control, clock, MMIO regmap, codec reset/sync GPIOs, DMA addresses, registers the component/DAI, and hooks Tegra PCM.
- Integration/risks/study notes: Depends on `tegra20_ac97.h`, GPIO descriptors, reset, clock, regmap, ASoC AC’97 ops, and Tegra PCM helper APIs; the singleton `workdata` is the main architectural limitation and makes multi-instance support effectively impossible in this design.
