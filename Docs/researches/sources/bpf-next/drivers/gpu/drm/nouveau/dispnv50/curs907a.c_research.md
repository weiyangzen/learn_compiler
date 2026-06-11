# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs907a.c

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs907a.c`
- Purpose: `907a` cursor wrapper over the `507a` implementation with a different per-head interlock bit encoding.
- Key details: `interlock_data` uses `0x00000001 << (head * 4)` instead of the older `* 8`. Study note: functionality is otherwise inherited entirely from `curs507a`.
