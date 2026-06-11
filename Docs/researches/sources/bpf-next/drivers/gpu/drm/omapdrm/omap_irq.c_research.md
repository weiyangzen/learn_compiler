# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_irq.c

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_irq.c`
- Purpose: interrupt registration, mask management, vblank/framedone enablement, wait-for-IRQ infrastructure, and top-half IRQ dispatch for OMAP DRM.
- Important symbols: `struct omap_irq_wait`, `omap_irq_update()`, `omap_irq_wait_init()/omap_irq_wait()`, `omap_irq_enable_vblank()`, `omap_irq_enable_framedone()`, `omap_irq_handler()`, `omap_drm_irq_install()/uninstall()`.
- Dependencies: DRM vblank core, `omap_drv.h` callbacks (`omap_crtc_*`), DISPC register/IRQ helpers (`dispc_*`), wait queues, spinlocks, ratelimit helpers.
- Integration role: centralizes hardware IRQ mask composition from persistent masks plus transient waiters, then fans interrupts out to DRM vblank accounting, CRTC error/framedone handlers, and synchronous wait users.
- Risks: `omap_irq_wait()` returns `-1` on timeout instead of a standard errno; waiter `count` is decremented once per matching interrupt and can go negative; correctness depends on `wait_lock` discipline around both mask updates and waiter list mutation.
- Study notes: install path pre-enables OCP errors, FIFO underflow IRQs for existing planes, and sync-lost IRQs for all managers; vblank IRQs are toggled dynamically per CRTC.
