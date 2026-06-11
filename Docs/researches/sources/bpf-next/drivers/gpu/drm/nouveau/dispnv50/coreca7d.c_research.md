# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/coreca7d.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/coreca7d.c`
- Purpose: Blackwell-era core backend with physical-address-based notifier/CRC plumbing and expanded head/window/tile setup.
- Important symbols: `coreca7d_update()` writes notifier surface physical address (`SET_SURFACE_ADDRESS_*_NOTIFIER`) instead of relying on CTXDMAs; `coreca7d_init()` configures 8 windows and 4 heads, sets `WINDOW_SET_PHYSICAL(i)`, `HEAD_SET_TILE_MASK(i)`, and `TILE_SET_TILE_SIZE(i)`, then marks `assign_windows = true`. Dependencies: `pushc97b`, `clca7d`, `nouveau_bo`, shared `corec37d_*` notifier/caps helpers. Risk/study note: hardcoded `windows = 8, heads = 4` and physical-address semantics are the main ABI-sensitive shifts.
