# Research: sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.c

Source group: `group-003491-eb06cc447248`
Grouped report: `Docs/researches/groups/group-003491-eb06cc447248_research.md`

## `sources/bpf-next/drivers/video/fbdev/omap2/omapfb/dss/dispc-compat.c`
Purpose: Compatibility IRQ and output-enable helper layer for DISPC, including ISR registration multiplexing, error handling, and sync wait helpers.

Important symbols/configuration: `DISPC_IRQ_MASK_ERROR` defines the default set of serious hardware faults. `struct omap_dispc_isr_data` and fixed-size `registered_isr[8]` implement an internal ISR fan-out registry. `dispc_compat` also tracks deferred error work and optional IRQ statistics. `omap_dispc_register_isr()` / `omap_dispc_unregister_isr()` manage callbacks; `omap_dispc_irq_handler()` dispatches them and quarantines unhandled error IRQs for `dispc_error_worker()`. Sync helpers include `dispc_mgr_enable_sync()`, `dispc_mgr_disable_sync()`, and `omap_dispc_wait_for_irq_interruptible_timeout()`.

Dependencies: DISPC register accessors from `dispc.c`, DSS feature queries, Linux workqueue/completion/interrupt APIs, and optional debugfs stats hooks.

Integration role: Shields higher layers from raw DISPC IRQ handling. `apply.c` depends on this file for VSYNC/FRAMEDONE waiting and dynamic ISR registration. It also owns recovery actions like disabling underflowing overlays or restarting outputs after sync loss.

Risks: The ISR registry is capped at eight entries. Error handling is intentionally destructive: FIFO underflow disables overlays; sync lost restarts managers with video overlays disabled; OCP errors disable all managers. Callback dispatch copies the ISR table outside the spinlock, which is correct for reentrancy but requires careful reasoning about unregister races.

Study notes: Separate “notification IRQs” from “error IRQs.” The former are multiplexed to clients; the latter are masked, accumulated, and repaired asynchronously.
