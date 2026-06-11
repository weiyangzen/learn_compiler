# Research: sources/bpf-next/sound/soc/loongson/loongson_i2s.h

Source group: `group-004363-199f35d3c822`
Grouped report: `Docs/researches/groups/group-004363-199f35d3c822_research.md`

## `sources/bpf-next/sound/soc/loongson/loongson_i2s.h`
Purpose: common register definitions and shared state structures for Loongson I2S.

Important symbols/configuration: register offsets `LS_I2S_*`, control bits `I2S_CTRL_*`, driver name `LS_I2S_DRVNAME`, `struct loongson_dma_data`, and `struct loongson_i2s`.

Dependencies/integration: used by the shared I2S code plus both PCI and platform wrappers; unions let the same struct hold either generic DMAengine DAI data or custom PCI-DMA metadata.

Risks/study notes: the union design is central to the split implementation: PCI uses `tx_dma_data/rx_dma_data`, platform uses `playback_dma_data/capture_dma_data`. Misinterpreting which transport is active would corrupt field usage.
