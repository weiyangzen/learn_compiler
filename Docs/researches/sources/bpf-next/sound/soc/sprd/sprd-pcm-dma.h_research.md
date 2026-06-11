# Research: sources/bpf-next/sound/soc/sprd/sprd-pcm-dma.h

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sprd/sprd-pcm-dma.h`
- Purpose: shared internal header for Spreadtrum PCM DMA and compress code. It defines the PCM DMA parameter block, DSP progress structure, compressed-stream parameter ABI, callback hooks, and backend ops table.
- Dependencies/integration: `sprd-pcm-dma.c` consumes `sprd_pcm_dma_params`; `sprd-pcm-compress.c` uses `sprd_compr_playinfo`, `sprd_compr_params`, and `sprd_compr_ops`; machine/DSP glue is expected to populate `struct sprd_compr_data`.
- Risks/study notes: `info_phys`/`info_size` are fixed-width `u32`, so the interface assumes 32-bit DMA addressing; this header is the boundary between ALSA platform code and backend DSP logic, so any struct change has broad impact.
