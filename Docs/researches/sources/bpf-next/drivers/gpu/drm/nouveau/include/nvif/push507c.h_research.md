# Research: sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push507c.h

Source group: `group-001733-554ecf054b1f`
Grouped report: `Docs/researches/groups/group-001733-554ecf054b1f_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/include/nvif/push507c.h`
Packet helpers for NV507C DMA method streams. `PUSH_HDR()` emits method headers with `METHOD_COUNT`/`METHOD_OFFSET`; `PUSH_JUMP()` emits JUMP packets; `PUSH_MTHD_HDR` and `PUSH_MTHD_INC` connect this format back to generic `push.h` macros. Integration role is another packet ABI specialization; main study point is how each class header maps generic `PUSH_*` machinery onto different field layouts.
