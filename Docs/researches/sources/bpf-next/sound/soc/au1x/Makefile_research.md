# Research: sources/bpf-next/sound/soc/au1x/Makefile

Source group: `group-004267-0dc039a099ea`
Grouped report: `Docs/researches/groups/group-004267-0dc039a099ea_research.md`

## `sources/bpf-next/sound/soc/au1x/Makefile`
- Purpose: build map for Au1x ASoC objects.
- Important symbols/config: separate composite objects for PSC DBDMA/I2S/AC97 and older DMA/AC97C/I2SC paths, plus board objects `snd-soc-db1000` and `snd-soc-db1200`.
- Dependencies/integration: `obj-$(CONFIG_...)` mirrors the Kconfig split exactly; board objects are built only when their board symbols are enabled.
- Risks: none in logic; the file is straightforward linkage glue.
- Study notes: this layout makes it easy to see that `db1200.o` is the single machine driver covering multiple board/product-ID variants.
