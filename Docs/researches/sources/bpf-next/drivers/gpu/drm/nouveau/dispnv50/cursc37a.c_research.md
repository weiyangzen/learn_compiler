# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/cursc37a.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/cursc37a.c`
- Purpose: Volta-style cursor immediate channel methods with `c37a` register programming.
- Important symbols: `cursc37a_update()` writes `NVC37A.UPDATE = 1`; `cursc37a_point()` uses indexed `SET_CURSOR_HOT_SPOT_POINT_OUT(0)`; constructor still delegates to `curs507a_new_()` for plane creation/object setup. Risk/study note: only the immediate programming ops change; acquisition/validation logic still comes from `curs507a`.
