# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk208.fuc5.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/gpcgk208.fuc5.h`
- Purpose: embeds GK208 GPC firmware in `fuc5` format, a later microcode encoding than the `fuc3` blobs above.
- Important symbols/config: `gk208_grgpc_data[]` keeps the GF117/GK104-style data ABI; `gk208_grgpc_code[]` preserves familiar routine names (`queue_*`, `nv_rd32`, `mmctx_*`, `strand_*`, `init`, `main`, `ih`, `ctx_redswitch`, `ctx_xfer`) but with a different binary encoding and control-word style.
- Dependencies: must be paired with a fuc5-capable firmware consumer; host-side code must still honor the same data-slot meanings.
- Integration role: per-GPC GR firmware for GK208-class parts, functionally analogous to the earlier gpc blobs but targeting a newer falcon ISA/version.
- Risks and study notes: the biggest hazard is treating fuc5 words like fuc3 words during tooling or reverse-engineering; compare labels and state-flow, not raw opcodes, when tracking behavior across generations.
