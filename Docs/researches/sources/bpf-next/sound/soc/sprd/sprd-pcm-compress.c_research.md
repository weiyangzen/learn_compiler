# Research: sources/bpf-next/sound/soc/sprd/sprd-pcm-compress.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sprd/sprd-pcm-compress.c`
- Purpose: Spreadtrum compressed-offload platform driver implementing a two-stage DMA pipeline: DDR buffer -> IRAM buffer -> DSP FIFO. Key pieces are `struct sprd_compr_stream`, `sprd_platform_compr_dma_config()`, trigger/copy/pointer ops, and the `sprd_platform_compress_ops` vtable.
- Dependencies/integration: depends on DMAengine, Spreadtrum DMA link-list support, ALSA compressed-offload core, and backend DSP hooks via `struct sprd_compr_ops` plus `struct sprd_pcm_dma_params`. It is exported through the PCM DMA platform component from `sprd-pcm-dma.c`.
- Risks/study notes: buffer pointer arithmetic in `open()` is visibly suspect because `dma[0].virt/phys`, `info_area/info_phys`, and `dma[1].virt/phys` are placed at or beyond the allocated buffer ends; `get_codec_caps()` fills AAC data into `descriptor[1]` while also reporting `num_descriptors = 2`; `copy()` wraps the stage-1 ring without visible occupancy checks, so overwrite control likely depends on unseen higher-layer flow control.
