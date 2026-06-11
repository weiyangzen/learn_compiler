# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/gr.h`
- Purpose: private structures for R535 GR context management.
- Important symbols: `struct r535_gr_chan`, `struct r535_gr`, `R515_GR_MAX_CTXBUFS`, and `r535_gr_get_ctxbuf_info()`.
- Dependencies/integration: shared between generic RM GR glue and `r535/gr.c`.
- Risks/study notes: fixed max-context-buffer count is a hard limit in this code.
