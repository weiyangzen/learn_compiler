# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgf117.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgf117.fuc3.h`
- Purpose: embeds GF117 hub firmware for global GR context management.
- Important symbols/config: visible data layout matches `hubgf100.fuc3.h`; the code retains the same high-level routines for queueing, MMIO, `mmctx_*`, strands, `init`, `main`, interrupt handling, and context transfer.
- Dependencies: same hub/GPC firmware pairing and same host-managed data ABI as the GF100 hub blob.
- Integration role: hub-side coordinator for GF117-class GR context switching, sitting above the per-GPC firmware.
- Risks and study notes: in the provided text this blob appears effectively the same as GF100, so useful investigation is less about this header alone and more about where GF117-specific behavior is introduced elsewhere in the GR stack.
