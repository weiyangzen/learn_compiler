# Research: sources/bpf-next/sound/soc/amd/raven/acp3x-pcm-dma.c

Source group: `group-004265-3ed803e437e0`
Grouped report: `Docs/researches/groups/group-004265-3ed803e437e0_research.md`

## `sources/bpf-next/sound/soc/amd/raven/acp3x-pcm-dma.c`
- Purpose: Raven ACP3x PCM DMA engine, IRQ handler, page-table/ring-buffer programming, ALSA component implementation, and PM restore.
- Important symbols/config: `i2s_irq_handler()`, `config_acp3x_dma()`, `acp3x_dma_open()/hw_params()/pointer()/close()`, `acp3x_resume()`, hardware capability tables for playback/capture.
- Dependencies/integration: platform device `"acp3x_rv_i2s_dma"` from the PCI driver; interacts with CPU DAI and machine-card `acp3x_platform_info` to decide BT vs SP stream routing; uses `acp_get_byte_count()` from `acp3x.h`.
- Risks/study notes: `acp3x_dma_close()` clears substream pointers but does not `kfree()` `runtime->private_data`, unlike newer drivers. `acp3x_resume()` only restores one playback and one capture stream, using `play_stream`/`capture_stream`; SP-side second stream pointers are handled separately but only one set of `reg_val/frmt_val` survives each branch.
