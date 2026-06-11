# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramseq.h

Source group: `group-001749-eb34180b9fc6`
Grouped report: `Docs/researches/groups/group-001749-eb34180b9fc6_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/fb/ramseq.h`
- Purpose: thin macro layer mapping RAM-sequencing operations onto generic `hwsq` helpers.
- Important symbols: `ram_init`, `ram_exec`, `ram_rd32`, `ram_wr32`, `ram_mask`, `ram_wait_vblank`, `ram_nsec`; register operands are resolved by token pasting onto `r_<addr>` members inside the sequence struct.
- Dependencies/integration: depends only on `<subdev/bus/hwsq.h>` and is the convenience API used throughout `ramnv50.c`.
- Risks/study notes: macro-heavy API hides types and side effects; field naming must exactly match the macro convention.
