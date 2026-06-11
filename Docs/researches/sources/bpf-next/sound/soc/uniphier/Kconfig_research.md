# Research: sources/bpf-next/sound/soc/uniphier/Kconfig

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/uniphier/Kconfig`
Kconfig menu for UniPhier ASoC support. It defines the core AIO CPU DAI driver, LD11/LD20 and PXs2 device drivers selecting it, and the internal EveA codec, with `REGMAP_MMIO` and `SND_SOC_COMPRESS` selected where needed. Integration role is feature composition: board/device drivers depend on `SND_SOC_UNIPHIER_AIO`, while codec support is separate. Risk is configuration coupling; disabling AIO removes dependent machine/device support. Study notes: compress support is attached to the AIO core, matching the presence of `aio-compress.c`.
