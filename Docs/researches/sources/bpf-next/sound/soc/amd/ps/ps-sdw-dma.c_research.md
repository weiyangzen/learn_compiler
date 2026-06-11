# Research: sources/bpf-next/sound/soc/amd/ps/ps-sdw-dma.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/ps/ps-sdw-dma.c`
- Purpose: SoundWire DMA backend for Pink Sardine, translating ALSA substreams into ACP SDW ring-buffer, FIFO, IRQ-mask, and enable-register programming for ACP63 and ACP70+ layouts.
- Important symbols/config: per-revision register tables `acp63_sdw*_dma_reg[]` / `acp70_sdw*_dma_reg[]`, enable-register arrays, `acp63_sdw_dma_hw_params()`, `acp63_sdw_dma_enable()`, `acp63_restore_sdw_dma_config()` / `acp70_restore_sdw_dma_config()`.
- Dependencies/integration: platform device `"amd_ps_sdw_dma"` from the PCI driver; ALSA CPU DAI identity comes from SoundWire manager DAIs (`cpu_dai->id`, `snd_soc_dai_get_drvdata()` -> `amd_sdw_manager`). Parent IRQ code in `pci-ps.c` sets per-stream interrupt bits that `ps-common.c` converts into `snd_pcm_period_elapsed()`.
- Risks/study notes: the file encodes two distinct ABI maps: ACP63 SDW1 only has one TX/one RX stream, whereas ACP70+ SDW1 has six logical stream slots. Resume correctness depends on restoring both page tables and watermark/interrupt state for every still-open substream.
