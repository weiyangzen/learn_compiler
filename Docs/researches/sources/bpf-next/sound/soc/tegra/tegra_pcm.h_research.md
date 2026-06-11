# Research: sources/bpf-next/sound/soc/tegra/tegra_pcm.h

Source group: `group-004399-ddbe0050b7f7`
Grouped report: `Docs/researches/groups/group-004399-ddbe0050b7f7_research.md`

## `sources/bpf-next/sound/soc/tegra/tegra_pcm.h`
- Purpose: Function declarations for the Tegra PCM helper layer.
- Important symbols: open/close/hw_params/pointer/new hooks plus platform registration helpers.
- Dependencies: DMAengine PCM and ALSA core headers.
- Integration role: Shared include for Tegra CPU DAI drivers and components wiring common PCM callbacks.
- Risks: header is thin; behavior lives entirely in `tegra_pcm.c`.
- Study notes: exported API separates PCM component-style callbacks from platform registration functions.
