# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cmdbuf.c

Source group: `group-001825-9fdad38ca333`
Grouped report: `Docs/researches/groups/group-001825-9fdad38ca333_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_cmdbuf.c`
- Purpose: implements the modern SVGA command-buffer manager, including buffer allocation, queueing, submission, completion processing, preemption, restart after device-reported command errors, and small inline kernel submissions.
- Important symbols:
  - manager state: `struct vmw_cmdbuf_man`, per-context queues `struct vmw_cmdbuf_context`, per-buffer metadata `struct vmw_cmdbuf_header`.
  - allocation paths: inline space (`VMW_CMDBUF_INLINE_SIZE`, `vmw_cmdbuf_space_inline()`), pooled space (`vmw_cmdbuf_space_pool()`), and public `vmw_cmdbuf_alloc()`.
  - current-buffer fast path: `vmw_cmdbuf_reserve_cur()`, `vmw_cmdbuf_commit_cur()`, `__vmw_cmdbuf_cur_flush()`.
  - submission/processing: `vmw_cmdbuf_ctx_add()`, `vmw_cmdbuf_ctx_submit()`, `vmw_cmdbuf_ctx_process()`, `vmw_cmdbuf_man_process()`, `vmw_cmdbuf_irqthread()`.
  - error recovery: `vmw_cmdbuf_work_func()` parses the failed command, skips it, preempts contexts, requeues remaining work.
  - lifecycle: `vmw_cmdbuf_man_create()`, `vmw_cmdbuf_set_pool_size()`, `vmw_cmdbuf_remove_pool()`, `vmw_cmdbuf_man_destroy()`, `vmw_cmdbuf_idle()`.
- Dependencies: DMA pools, DRM MM allocator, vmwgfx BO API for MOB-backed pools, SVGA command-buffer registers/status enums, IRQ waiter infrastructure.
- Integration role: alternative to direct FIFO writes for both kernel-generated commands and device-context command streams; `vmw_cmd.c` dispatches into it when `dev_priv->cman` exists.
- Risks:
  - recovery path is complex: it mutates command buffer pointers/lengths after `errorOffset`, preempts all contexts, then restarts queues.
  - allocation starvation is handled with `space_mutex`; large requests can block on pool space and rely on IRQ-driven reclamation.
  - inline and pooled headers have different freeing rules; misuse of `inline_space` is fatal.
- Study notes: trace the data flow `reserve -> write command bytes -> commit -> queue -> hardware status -> free/restart`. The “current buffer” is a special batching cache for small kernel submissions.
