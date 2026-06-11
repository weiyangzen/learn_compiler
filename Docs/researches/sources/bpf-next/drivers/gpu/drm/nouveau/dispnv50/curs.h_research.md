# Research: sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs.h

Source group: `group-001729-1f38609ac630`
Grouped report: `Docs/researches/groups/group-001729-1f38609ac630_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/curs.h`
- Purpose: cursor-window constructor declarations and shared `curs507a_new_()` helper prototype.
- Key details: separates generic helper from generation wrappers, with final public entry `nv50_curs_new()`. Integration role: included by head code and per-generation cursor files. Study note: immediate-window behavior is abstracted through `nv50_wimm_func` from `wndw.h`.
