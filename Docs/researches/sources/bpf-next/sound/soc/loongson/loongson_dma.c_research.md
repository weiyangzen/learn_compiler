# Research: sources/bpf-next/sound/soc/loongson/loongson_dma.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/loongson_dma.c`
Purpose: custom PCM/DMA component for the PCI Loongson I2S controller, using a hardware descriptor ring programmed from ALSA periods.

Important symbols/configuration: `struct loongson_dma_desc` matches hardware DMA descriptors; runtime state lives in `struct loongson_runtime_data`; `dma_desc_save()` snapshots current descriptor position; callbacks implement `trigger`, `hw_params`, `pointer`, `open/close`, `mmap`, and `pcm_new`. Exported component is `loongson_i2s_component`.

Dependencies/integration: depends on `struct loongson_dma_data` from `loongson_i2s.h`, IRQs supplied by the PCI wrapper, and the shared CPU DAI storing DMA data via `snd_soc_dai_get_dma_data()`. It is only linked into the PCI build.

Risks/study notes: descriptor count is capped by a single page of coherent memory; period count therefore depends on descriptor size rather than a hardware-reported limit. Several operations busy-wait on DMA control bits with `udelay()`. `pcm_new()` requests IRQs per substream/device slot, which assumes stable stream layout at component creation time.
