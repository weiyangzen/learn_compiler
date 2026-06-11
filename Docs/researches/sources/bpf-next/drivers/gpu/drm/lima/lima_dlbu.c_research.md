# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_dlbu.c

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_dlbu.c`
Purpose: Mali-450 DLBU support for distributing PP tile lists. Key symbols: `lima_dlbu_enable()/disable()` build PP masks, `lima_dlbu_set_reg()` writes task-provided DLBU registers, and `lima_dlbu_hw_init()` programs the master tile list physical/virtual addresses. Dependencies: device PP pipe, VM reserved address constants, and DLBU registers. Integration role: optional acceleration path used by the PP pipe when userspace submits a frame with `use_dlbu`. Study note: initialization hardwires DLBU virtual base to `LIMA_VA_RESERVE_DLBU`, so VM layout knowledge matters.
