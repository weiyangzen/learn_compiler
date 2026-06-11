# Research: sources/bpf-next/sound/soc/uniphier/Makefile

Source group: `group-004400-f41738d8791f`
Grouped report: `Docs/researches/groups/group-004400-f41738d8791f_research.md`

## `sources/bpf-next/sound/soc/uniphier/Makefile`
Build map for UniPhier ASoC objects. It groups `aio-core.o`, `aio-dma.o`, `aio-cpu.o`, and `aio-compress.o` into the core AIO module, adds SoC-specific wrappers `aio-ld11.o`/`aio-pxs2.o`, and builds `evea.o` separately for the internal codec. Integration role is straightforward Kbuild composition matching the Kconfig symbols. Risk is low; the important study point is that compress support is always linked into the AIO core object, not split behind a separate module.
