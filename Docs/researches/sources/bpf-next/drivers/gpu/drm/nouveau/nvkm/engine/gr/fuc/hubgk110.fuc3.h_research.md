# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk110.fuc3.h

Source group: `group-001742-50f959013076`
Grouped report: `Docs/researches/groups/group-001742-50f959013076_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/engine/gr/fuc/hubgk110.fuc3.h`
- Purpose: embeds GK110 hub firmware, structurally close to GK104 but with revised status checks and some context-service targets.
- Important symbols/config: the same major routines exist (`init_gpc`, channel-switch branches, `ctx_4170s/w`, `ctx_redswitch`, `ctx_86c`, `ctx_mem`, `ctx_load`, `ctx_chan`, `ctx_mmio_exec`, `ctx_xfer`), but several checks use widened constants (`0x37`/`0x30`-style in the raw words) and `ctx_86c` targets a different immediate (`a88c` visible in code).
- Dependencies: same hub/GPC firmware contract and same fixed data-layout ABI.
- Integration role: GK110-specific hub-side GR state machine, adapting the GK104 design to changed hardware status encoding or register protocol.
- Risks and study notes: the danger is underestimating the significance of the small immediate changes; study it as a semantic delta from `hubgk104.fuc3.h`, not as a separate design.
