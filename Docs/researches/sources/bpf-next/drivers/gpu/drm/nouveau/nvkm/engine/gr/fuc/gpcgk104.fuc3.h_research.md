# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk104.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk104.fuc3.h`
- Purpose: embeds GK104 GPC firmware for Kepler-era GR context operations.
- Important symbols/config: visible data layout matches the GF117-style form with `unk_count`/`unk_mask`; the code structure also matches the GF117-style queue, MMIO, `mmctx_*`, `strand_*`, `init_unk_*`, `main`, `ih`, and `ctx_xfer` routines.
- Dependencies: same firmware ABI expectations as GF117, with the host loader responsible for installing the blob into the correct falcon/FECS environment.
- Integration role: serves as the Kepler per-GPC microcontroller program coordinating local context work during GR context switches.
- Risks and study notes: in the provided excerpt this blob appears structurally identical or near-identical to GF117, so review should focus on whether Kepler differences are encoded elsewhere rather than assuming this file alone explains behavior changes.
