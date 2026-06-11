# Research: sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq.c

Source group: `group-001375-9515705b1532`
Grouped report: `Docs/researches/groups/group-001375-9515705b1532_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/amdgpu_dm/amdgpu_dm_irq.c`
- Purpose: implements DM’s extra interrupt-dispatch layer on top of amdgpu’s base IRQ framework, with separate high-context immediate handlers and low-context workqueue-backed handlers.
- Important symbols:
  - `struct amdgpu_dm_irq_handler_data` stores the callback, arg, owning DM, IRQ source, list linkage, and deferred `work`.
  - Registration lifecycle: `amdgpu_dm_irq_register_interrupt()`, `amdgpu_dm_irq_unregister_interrupt()`, `amdgpu_dm_irq_init()`, `amdgpu_dm_irq_fini()`.
  - Dispatch path: base IRQ hooks all route to `amdgpu_dm_irq_handler()`, which maps IV entries to `dc_irq_source`, ACKs via `dc_interrupt_ack()`, runs high handlers immediately, and schedules low handlers.
  - Power-management helpers: `amdgpu_dm_irq_suspend()`, `amdgpu_dm_irq_resume_early()`, `amdgpu_dm_irq_resume_late()`, plus HPD init/fini.
  - Base-driver hook setup: `amdgpu_dm_set_irq_funcs()` populates `adev->*_irq.funcs`.
- Dependencies:
  - Depends on base amdgpu IRQ source registration, DC interrupt control (`dc_interrupt_set`, `dc_interrupt_to_irq_source`, `dc_interrupt_ack`), DRM connector iteration, and system workqueues.
- Integration role: central mediation point between hardware display interrupts, DC interrupt source numbering, and DM subcomponent callbacks such as HPD, vblank-related features, pageflip, DMUB outbox, and trace events.
- Risks:
  - `remove_irq_handler()` matches handlers by function pointer equality, not by unique registration token, so duplicate registrations of the same function are ambiguous.
  - `amdgpu_dm_irq_schedule_work()` may clone the first handler into a newly allocated list element if all existing work items are already queued; this unusual scaling behavior can complicate lifetime reasoning.
  - Suspend/resume toggles only selected interrupt classes, relying on other code paths for flip/vblank re-enable.
- Study notes:
  - The file-level doc block is valuable: it explains the layering between DRM/base amdgpu IRQ tables and DM’s own high/low handler lists.
  - HPD setup shows the mismatch between BIOS-reported HPD sources and `mode_info.num_hpd`, with fallback to direct `dc_interrupt_set()`.
