# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cmd.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cmd.c`
- Purpose: abstracts command submission over either legacy FIFO or command-buffer manager, plus capability probes and fence/query helpers.
- Important symbols:
  - capability checks: `vmw_supports_3d()`, `vmw_fifo_have_pitchlock()`, `vmw_cmd_supported()`.
  - FIFO lifecycle: `vmw_fifo_create()`, `vmw_fifo_destroy()`, `vmw_fifo_ping_host()`.
  - reservation/commit: `vmw_local_fifo_reserve()`, `vmw_local_fifo_commit()`, `vmw_cmd_ctx_reserve()`, `vmw_cmd_commit()`, `vmw_cmd_commit_flush()`, `vmw_cmd_flush()`.
  - synchronization: `vmw_fifo_wait[_noirq]()`, `vmw_cmd_send_fence()`.
  - query barrier helpers: `vmw_cmd_emit_dummy_[legacy|gb]_query()`, `vmw_cmd_emit_dummy_query()`.
- Dependencies: SVGA registers/FIFO memory, optional `vmw_cmdbuf_*` manager, IRQ waiter helpers, fence manager, dummy query BO.
- Integration role: lowest-level producer of device commands; every higher resource/context/binding path eventually reaches these reserve/commit entry points.
- Risks:
  - FIFO reserve/commit logic must preserve wraparound semantics and reserved-space protocol exactly.
  - local FIFO path mixes mutexes, rwsem, memory barriers, and interrupt-driven wakeups; easy area for concurrency regressions.
  - `vmw_cmd_ctx_reserve()` returns `NULL` if a context ID is requested but command buffers are unavailable.
- Study notes: split the file mentally into three layers: capability probing, FIFO engine, and thin dispatch wrappers that choose FIFO vs command-buffer manager.
