# Research: sources/bpf-next/sound/soc/img/Kconfig

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/img/Kconfig`
- Purpose: Kconfig menu for Imagination Technologies ASoC components in this subtree.
- Important symbols/configuration: separate tristates for `IMG_I2S_IN`, `IMG_I2S_OUT`, `IMG_PARALLEL_OUT`, `IMG_SPDIF_IN`, `IMG_SPDIF_OUT`, and `IMG_PISTACHIO_INTERNAL_DAC`; most controller drivers select `SND_SOC_GENERIC_DMAENGINE_PCM`.
- Dependencies: menu depends on `MIPS || COMPILE_TEST`; controller entries rely on DMAengine PCM, while the internal DAC is a plain codec-style component.
- Integration role: exposes the full IMG controller/codec family to Kconfig.
- Risks: no fine-grained dependency encoding for clocks/resets/regulators; runtime probe paths must absorb missing resources.
- Study notes: useful map of the subtree: five digital transport blocks plus one internal DAC codec.
