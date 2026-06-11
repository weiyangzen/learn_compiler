# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs507a.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs507a.c`
- Purpose: baseline cursor immediate channel implementation: plane validation, hotspot updates, interlocked cursor updates, and user object construction.
- Important symbols/config: `curs507a_space()` polls `FREE.COUNT`; `curs507a_update()` emits `UPDATE` with core interlock disabled; `curs507a_acquire()` enforces square cursor, packed pitch, no source offsets, and delegates layout/format checks to `head->func`; `curs507a_prepare()` forces a core lock when cursor backing handle/offset changes. Integration role: shared constructor backbone for later cursor classes. Risk/study note: cursor scanout address is tracked in head state, not pushed directly here.
