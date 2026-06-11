# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgm107.fuc5.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgm107.fuc5.h`
- Purpose: embeds GM107 Maxwell GPC firmware, adding more explicit TPC-strand handling and a larger context-management surface.
- Important symbols/config: beyond the standard queue/MMIO/mmctx helpers, the code introduces `tpc_strand_wait`, `tpc_strand_init_tpc_loop`, `tpc_strand_init_idx_loop`, and many context-specific service routines such as `ctx_4160s`, `ctx_4170s`, `ctx_4170w`, `ctx_86c`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, and `ctx_xfer_no_post_mmio`.
- Dependencies: loaded through the GR firmware path and coordinated with matching hub firmware plus host-side context image setup.
- Integration role: Maxwell’s per-GPC microcontroller appears to take on more orchestration locally, especially around per-TPC strand initialization and post-switch state handling.
- Risks and study notes: this file is materially more complex than earlier GPC blobs, so the main study path is following the higher-level lifecycle from `init` to `main` to the various `ctx_*` helpers rather than starting from raw opcodes.
