# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgf100.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgf100.fuc3.h`
- Purpose: embeds GF100 GR GPC firmware as raw `fuc3` data/code arrays for GPU-side context/MMIO management.
- Important symbols/config: `gf100_grgpc_data[]` defines the shared-memory layout (`gpc_mmio_list_*`, `tpc_mmio_list_*`, `cmd_queue`, `gpc_id`, `tpc_count`, `tpc_mask`); `gf100_grgpc_code[]` contains labeled routines for queueing, MMIO read/write, `mmctx_*`, `strand_*`, `ctx_init_strand_loop`, `init`, `main`, `ih`, `ctx_redswitch`, and `ctx_xfer`.
- Dependencies: consumed by the Nouveau GR firmware loader and coupled to matching hub firmware plus host-side register programming; the code assumes the exact data-slot ABI shown by the comments and offsets.
- Integration role: this is the per-GPC executor that performs low-level context work close to TPC/GPC hardware instead of relying purely on CPU-side register pokes.
- Risks and study notes: the arrays are opaque machine words, so correctness depends on exact offsets and code/data agreement; start by mapping labels to the data layout and compare later GPC blobs to see how the microcode contract evolves.
