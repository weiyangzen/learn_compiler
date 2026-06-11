# Research: sources/bpf-next/drivers/gpu/drm/lima/lima_ctx.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/lima/lima_ctx.h`
Purpose: context structures and API declarations. Important symbols: `struct lima_ctx` with `kref`, device pointer, per-pipe scheduler contexts, debug name/PID; `struct lima_ctx_mgr` with mutex+xarray. Integration role: shared between ioctl layer and context implementation. Study note: `context[lima_pipe_num]` shows the driver keeps separate scheduler context state for GP and PP.
