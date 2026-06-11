# Research: sources/bpf-next/sound/soc/sprd/sprd-pcm-dma.c

Source group: `group-004394-b026913457d1`
Grouped report: `Docs/researches/groups/group-004394-b026913457d1_research.md`

## `sources/bpf-next/sound/soc/sprd/sprd-pcm-dma.c`
- Purpose: Spreadtrum PCM DMA platform component for standard ALSA PCM plus compressed-offload registration. Important symbols are `struct sprd_pcm_dma_private`, `sprd_pcm_hardware`, DMA channel request/release, SG/link-list preparation in `hw_params()`, and trigger/pointer ops.
- Dependencies/integration: uses DMAengine plus Spreadtrum link-list extensions, registers an ASoC component/PCM platform, and attaches `sprd_platform_compress_ops` so the same platform device serves both PCM and compressed streams.
- Risks/study notes: `hw_free()` releases DMA channels but leaves `dma_private->params` set, so a later `hw_params()` can skip re-requesting channels and operate on `NULL` channel pointers; `pointer()` treats `state.residue` like an address-derived quantity, so correctness depends on nonstandard DMA status semantics; `SPRD_PCM_DMA_BRUST_LEN` is likely a typo but used consistently for buffer/period step constraints.
