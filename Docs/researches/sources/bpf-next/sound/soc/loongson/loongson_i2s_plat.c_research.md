# Research: sources/bpf-next/sound/soc/loongson/loongson_i2s_plat.c

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/loongson_i2s_plat.c`
Purpose: platform-device wrapper for Loongson I2S on SoCs using generic DMAengine PCM rather than the custom PCI DMA block.

Important symbols/configuration: local PCM hardware and `snd_dmaengine_pcm_config`, APB DMA routing helper `loongson_i2s_apbdma_config()`, `loongson_pcm_open()` constraint tweaks, and `loongson_i2s_plat_probe()`. Probe configures DMA mux registers, maps controller MMIO, initializes generic DMA addresses/burst sizes, enables the input clock, then registers the shared CPU DAI and DMAengine PCM.

Dependencies/integration: uses `loongson_i2s.h`, generic DMAengine PCM, DT compatible `loongson,ls2k1000-i2s`, and the shared PM ops from `loongson_i2s.c`.

Risks/study notes: it renames the device to `loongson-i2s`, which affects component/platform matching by name. DMA mux programming is hard-coded to channels 2 and 3 via bit offsets, so board integration depends on that fixed APB DMA layout.
