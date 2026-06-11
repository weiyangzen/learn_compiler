# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gr.c

Source group: `group-001750-d5c64ef9a54f`
Grouped report: `Docs/researches/groups/group-001750-d5c64ef9a54f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/gr.c`
- Purpose: r570 GR backend for TPC/GPC discovery, scrubber-channel lifecycle, and GR context/zcull metadata fetch.
- Important symbols: `r570_gr_tpc_mask`, `r570_gr_gpc_mask`, `r570_gr_scrubber_ctrl`, `r570_gr_scrubber_init`, `r570_gr_scrubber_fini`, `r570_gr_get_ctxbufs_and_zcull_info`, table `r570_gr`.
- Dependencies: GR/FIFO/MMU internals, `nvrm/gr.h`, `nvrm/engine.h`, RM control/alloc helpers, shared r535 GR helpers like `r535_gr_promote_ctx` and `r535_gr_get_ctxbuf_info`.
- Integration role: implements the r570 `.gr` API and adds the special scrubber-channel setup path for selected TU10x chipsets.
- Risks: scrubber bring-up spans chid allocation, inst memory, VMM creation, RM channel/object allocation, context promotion, and a private RM workaround control; partial-failure cleanup must stay correct.
- Study notes: the scrubber path is chipset-gated and not universal. The context-buffer query path combines static per-engine buffer sizes with separate zcull geometry info, then marks `has_zcull_info` for later consumers.
