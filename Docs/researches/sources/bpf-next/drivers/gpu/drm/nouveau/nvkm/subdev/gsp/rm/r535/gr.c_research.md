# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gr.c

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r535/gr.c`
- Purpose: R535-specific GR context-buffer discovery, golden-context initialization, and per-channel context promotion.
- Important symbols: `r535_gr_promote_ctx()` builds `NV2080_CTRL_GPU_PROMOTE_CTX` requests; `r535_gr_chan_new()` allocates per-channel promoted context state; `r535_gr_get_ctxbuf_info()` translates RM buffer IDs into allocation/mapping policy; `r535_gr_oneinit()` allocates a temporary golden channel/VMM, fetches RM context-buffer requirements, promotes a golden context, and primes RM by allocating a 3D object; `r535_gr_dtor()` frees cached global buffers.
- Dependencies/integration: depends on FIFO channel allocation, VMM/memory mapping, RM internal static GR info controls, and the generic RM GR wrapper in `rm/gr.c`.
- Risks/study notes: context-buffer mapping is heuristic and partially hardcoded; global vs per-channel ownership is subtle; the oneinit unwind path is long and failure-prone.
