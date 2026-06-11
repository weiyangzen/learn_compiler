# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gp10b.c

Source group: `group-001754-42f204e91c77`
Grouped report: `Docs/researches/groups/group-001754-42f204e91c77_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/subdev/privring/gp10b.c`
- Purpose: GP10B privring init variant with GK104-style interrupt handler.
- Important symbols/deps: `gp10b_privring_init()` clears `0x1200a8`, initializes the ring, and sets timeout config at `0x009080`.
- Integration/risk/study notes: similar minimal-delta pattern as GF117. Hardware behavior appears mostly inherited from GK104, with only reset/init register differences.
