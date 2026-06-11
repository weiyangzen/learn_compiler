# Research: sources/bpf-next/sound/soc/starfive/Kconfig

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/starfive/Kconfig`
- Purpose: build-time selection for StarFive ASoC drivers. It exposes `SND_SOC_JH7110_PWMDAC` and `SND_SOC_JH7110_TDM`.
- Dependencies/integration: both depend on `COMPILE_TEST || ARCH_STARFIVE` and `HAVE_CLK`; PWMDAC additionally selects `SND_SOC_SPDIF`, both select `SND_SOC_GENERIC_DMAENGINE_PCM`.
- Risks/study notes: this file is the only visible place tying these drivers into Kconfig; the selects imply the runtime data path is generic DMAengine PCM rather than a custom PCM platform.
