# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgf100.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgf100.fuc3.h`
- Purpose: embeds GF100 GR hub firmware, the global companion to GPC firmware for channel/context coordination across the full graphics engine.
- Important symbols/config: `gf100_grhub_data[]` defines global state slots (`hub_mmio_list_*`, `gpc_count`, `rop_count`, `cmd_queue`, `ctx_current`, channel MMIO metadata, `xfer_data`, and `hub_mmio_list_base`); `gf100_grhub_code[]` provides queue/MMIO helpers, `mmctx_*`, `strand_*`, `init`, `main`, `ih`, `hub_barrier_done`, `ctx_redswitch`, and `ctx_xfer`.
- Dependencies: depends on host firmware loading, matching GPC blobs, and the precise in-memory ABI between data offsets and microcode routines.
- Integration role: central GR hub controller that tracks current context/channel state and coordinates higher-level context transfer work before/after per-GPC execution.
- Risks and study notes: the file is effectively binary ABI, not maintainable C logic, so offset drift is dangerous; start by understanding the `ctx_current`, `chan_data`, and `xfer_data` regions because they are the visible interface between hub firmware and the rest of the driver.
