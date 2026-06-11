# Research: sources/bpf-next/sound/soc/dwc/Kconfig

Source group: `group-004351-7abb84abb872`
Grouped report: `Docs/researches/groups/group-004351-7abb84abb872_research.md`

## `sources/bpf-next/sound/soc/dwc/Kconfig`
Purpose: Kconfig menu for Synopsys DesignWare I2S ASoC support.

Important symbols/configuration: `SND_DESIGNWARE_I2S` builds the core driver and selects `SND_SOC_GENERIC_DMAENGINE_PCM`; it depends on `HAVE_CLK`. `SND_DESIGNWARE_PCM` enables a PIO-based PCM extension layered on top of the I2S driver for hardware without DMA.

Dependencies/integration: The second option depends directly on the first, so `dwc-pcm.c` is only linked when the core DesignWare I2S driver is enabled. The help text makes clear that DMA is the normal path and PIO is an extension.

Risks: No DT/Kconfig guard here distinguishes DMA-capable from PIO-only hardware; enabling `SND_DESIGNWARE_PCM` broadly adds alternate runtime paths that the core driver must select correctly.

Study notes: This menu maps directly to `Makefile` composition: one core object always, optional PIO helper object.
