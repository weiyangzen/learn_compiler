# Research: sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_irq.c

Source group: `group-001827-4933dfd1505d`
Grouped report: `Docs/researches/groups/group-001827-4933dfd1505d_research.md`

## `sources/bpf-next/drivers/gpu/drm/vmwgfx/vmwgfx_irq.c`
- Purpose: IRQ setup/teardown plus fast-path and threaded interrupt handling for fence completion, FIFO progress, and command-buffer events; also contains fallback waiting and generic waiter-mask programming helpers.
- Important symbols/configuration: `vmw_irq_handler()` acknowledges device IRQ status and converts fence/cmdbuf work into `IRQ_WAKE_THREAD`; `vmw_thread_fn()` performs heavier work (`vmw_fences_update`, `vmw_cmdbuf_irqthread`). `VMW_FENCE_WRAP` here is `1 << 24`, separate from fence-manager wrap logic. `vmw_seqno_passed()` combines cached seqno, explicit fence update, FIFO idle, and stale-marker detection.
- Dependencies: hardware register reads/writes, fence manager, cmdbuf manager, wait queues, PCI IRQ vector APIs, and waiter counters in `vmw_private`.
- Integration role: fence signaling and some command-buffer completions are IRQ-driven through this file. The fence subsystem depends on waiter enable/disable helpers here, and fallback polling waits reuse `vmw_seqno_passed()`/`vmw_fifo_idle()`.
- Risks: there are two wrap constants in the subsystem (`1<<24` here vs `1<<31` in `vmwgfx_fence.c`), which is intentional only if seqno domains differ; otherwise it deserves scrutiny. `vmw_fallback_wait()` mixes polling, sleep, optional FIFO shutdown, and fence writes, so it is easy to misuse in wrong locking context.
- Study notes: read `vmw_irq_handler()` and `vmw_thread_fn()` together, then `vmw_seqno_waiter_add/remove()` because fence signaling depends on that handshake. `vmw_irq_install()` shows the multi-vector setup but the logic is otherwise conventional.
