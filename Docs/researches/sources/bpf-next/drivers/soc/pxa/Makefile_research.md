# Research: sources/bpf-next/drivers/soc/pxa/Makefile

Source group: `group-003290-6d674111fde8`
Grouped report: `Docs/researches/groups/group-003290-6d674111fde8_research.md`

## `sources/bpf-next/drivers/soc/pxa/Makefile`
- Purpose: builds PXA/MMP SoC helper objects.
- Important symbols: `mfp.o` is shared by `CONFIG_PXA3xx` and `CONFIG_ARCH_MMP`; `ssp.o` is controlled by `CONFIG_PXA_SSP`.
- Integration role: `mfp.o` is a shared pinmux support library, while `ssp.o` is a discoverable platform driver.
- Study notes: `mfp.o` is not gated by a dedicated symbol in this directory.
