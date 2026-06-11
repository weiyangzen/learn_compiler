# Research: sources/bpf-next/drivers/gpu/drm/gma500/psb_irq.c

Source group: `group-001643-37644019d1ee`
Grouped report: `Docs/researches/groups/group-001643-37644019d1ee_research.md`

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_irq.c`
- Purpose: interrupt management for gma500 display and SGX blocks, including install/uninstall, pipe vblank enable/disable, top-half IRQ dispatch, pipestat handling, and frame counter reads.
- Important symbols: `gma_enable_pipestat()`, `gma_disable_pipestat()`, `gma_pipe_event_handler()`, `gma_irq_handler()`, `gma_irq_preinstall()/postinstall()`, `gma_crtc_enable_vblank()`, `gma_crtc_get_vblank_counter()`.
- Dependencies: DRM vblank/event APIs, psb power gating helpers, `psb_intel_reg.h` for pipe/status register offsets and bits, and `psb_reg.h` for SGX/VDC interrupt registers.
- Integration role: connects hardware interrupt status to DRM core vblank/page-flip delivery, hotplug callback dispatch, and SGX fault reporting; also coordinates with runtime display power access before touching some registers.
- Risks: pipestat clearing is intentionally retry-heavy because bits are “sticky”; vblank support is effectively wired for pipes A/B in several places even though helpers accept pipe 2; SGX fault logging is verbose but recovery is minimal.
- Study notes: distinguish VDC top-level mask bits from per-pipe `PIPE*STAT` second-level bits; the vblank counter reader shows how unsynchronized high/low frame registers are stabilized.
