# Research: sources/bpf-next/drivers/gpu/drm/omapdrm/omap_irq.h

Source group: `group-001758-0a0e0e997f43`
Grouped report: `Docs/researches/groups/group-001758-0a0e0e997f43_research.md`

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_irq.h`
- Purpose: declarations for OMAP DRM IRQ control and wait APIs.
- Important symbols: vblank/framedone toggles, install/uninstall, `omap_irq_wait_init`, `omap_irq_wait`.
- Dependencies: only lightweight DRM forward declarations and `u32`.
- Integration role: provides the IRQ surface used by CRTC and driver init code.
- Risks: header exposes opaque waiter allocation semantics; callers need to know that `omap_irq_wait()` frees the waiter.
- Study notes: pair with `omap_irq.c` to understand lifetime and timeout behavior.
