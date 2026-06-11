# Research: sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/intr.c

Source group: `group-001736-a8e7c0a23b26`
Grouped report: `Docs/researches/groups/group-001736-a8e7c0a23b26_research.md`

## `sources/bpf-next/drivers/gpu/drm/nouveau/nvkm/core/intr.c`
Purpose: core interrupt routing layer that maps subdev interrupt types to hardware leaves/masks, installs IRQ handlers, dispatches by priority, and manages per-handler enable state. Important symbols: `nvkm_intr_add/install/rearm/unarm/dtor`, `nvkm_inth_add/allow/block`, `nvkm_intr_xlat/find`, and the main `nvkm_intr()` ISR. Dependencies/integration: sits between device-specific interrupt backends and subdev `intr()` handlers, with run-time top-device mapping support. Risks/study notes: this is a central concurrency/robustness file; unhandled IRQs cause mask blocking to limit storms, and legacy subdev handler registration is deferred until first rearm.
