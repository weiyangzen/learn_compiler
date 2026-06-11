# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgf117.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgf117.fuc3.h`
- Purpose: embeds GF117-generation GPC microcode, extending the GF100 pattern with extra “unknown” unit tracking.
- Important symbols/config: data layout adds `unk_count` and `unk_mask`; code retains queue/MMIO/mmctx/strand/core control routines but adds `init_unk_loop`, `init_unk_next`, and a longer `ctx_xfer` path with more repeated transfer steps.
- Dependencies: same GR firmware-loading path as GF100, but now the host must populate the expanded data ABI including the extra unknown-unit fields.
- Integration role: GPU-side per-GPC controller for context setup/switch on GF117-class hardware, likely covering additional subunits beyond plain TPC enumeration.
- Risks and study notes: “unk_*” fields signal partially understood hardware, so regressions can hide behind apparently mechanical blob updates; compare this blob to `gpcgf100.fuc3.h` to isolate the minimum protocol/data-layout changes.
