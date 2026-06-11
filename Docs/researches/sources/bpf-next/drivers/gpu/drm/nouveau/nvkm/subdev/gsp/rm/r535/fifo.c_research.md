# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fifo.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/fifo.c`
- Purpose: RM-backed FIFO/runlist/channel implementation.
- Important symbols: channel alloc/write/clear path (`r535_chan_alloc`, `r535_chan_ramfc_write`, `r535_chan_ramfc_clear`), runlist and engine construction (`r535_fifo_runl_ctor`, `r535_fifo_xlat_rm_engine_type`, `r535_fifo_ectx_size`), recovery callback `r535_fifo_rc_triggered()`, and exported APIs `r535_fifo`/`r535_fifo_new()`.
- Dependencies/integration: depends on RM control/alloc transport, runlist/chid/vctx frameworks, GR oneinit for context prep, coherent DMA method buffers, and GPU class/engine tables.
- Risks/study notes: several operational hooks are no-ops (`start`, `stop`, runlist block/allow); CHID space is hardcoded to 2048; recovery/error handling spans RPC, DMA, and RM object lifetimes.
