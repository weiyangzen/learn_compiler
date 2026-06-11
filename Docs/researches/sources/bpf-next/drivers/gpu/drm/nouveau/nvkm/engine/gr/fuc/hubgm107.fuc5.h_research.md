# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgm107.fuc5.h

Source group: `group-001743-b75fe6a57501`
Grouped report: `Docs/researches/groups/group-001743-b75fe6a57501_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgm107.fuc5.h`
Purpose: embeds GM107 FECS/HUB falcon microcode as `gm107_grhub_data[]` and `gm107_grhub_code[]`; the data block defines a fixed ABI layout for queue state, current context slots, channel MMIO lists, transfer buffers, and the initial MMIO list base. Important symbols: label comments expose routine entrypoints such as `queue_put/get`, `nv_rd32/nv_wr32`, `mmctx_*`, `strand_*`, `ctx_*`, `ih`, `main`, and `error`, which is how host-side code/debuggers reason about opaque instruction words. Integration/risk/study notes: `gm107.c` wraps these arrays into `gf100_gr_ucode` for the internal-context-control path in `gf100_gr_init_ctxctl_int()`; offsets are firmware ABI and hardware-sensitive, so any data-layout drift would break context switching or FECS error handling.
