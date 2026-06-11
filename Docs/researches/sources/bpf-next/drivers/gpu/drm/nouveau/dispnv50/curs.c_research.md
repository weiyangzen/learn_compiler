# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs.c`
- Purpose: top-level cursor channel constructor dispatch by hardware class.
- Important symbols: ordered `curses[]` maps class constants to `curs507a_new`, `curs907a_new`, or `cursc37a_new`; `nvif_mclass()` probes the supported cursor-immediate channel class. Integration role: called from head creation to build one cursor plane per head. Study note: error is explicit if no cursor class matches.
