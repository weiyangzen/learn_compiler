# Research: sources/bpf-next/drivers/spi/spi-loongson-plat.c

Source group: `group-003305-cdd403819369`
Grouped report: `Docs/researches/groups/group-003305-cdd403819369_research.md`

## `sources/bpf-next/drivers/spi/spi-loongson-plat.c`
Platform-driver wrapper for the same Loongson core, using `devm_platform_ioremap_resource()` and the OF compatible `"loongson,ls2k1000-spi"`. It contributes binding/PM integration only; all transfer semantics, constraints, and risks are inherited from the shared core.
