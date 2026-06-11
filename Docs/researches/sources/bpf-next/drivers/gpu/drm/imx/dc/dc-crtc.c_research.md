# Research: sources/bpf-next/drivers/gpu/drm/imx/dc/dc-crtc.c

Source group: `group-001700-74f50720cdf2`
Grouped report: `Docs/researches/groups/group-001700-74f50720cdf2_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/dc/dc-crtc.c`
- Purpose: DRM CRTC implementation for each display pipeline, including mode validation, power sequencing, flush/enable/disable flows, scanout position, and IRQ handling.
- Important symbols: `dc_crtc_funcs`, `dc_helper_funcs`, IRQ/completion helper macros, `dc_crtc_atomic_*()` functions, `dc_crtc_request_irqs()`, `dc_crtc_init()`.
- Dependencies: DRM atomic/vblank helpers, PM runtime, component-provided `dc_fg`, `dc_ed`, `dc_cf`, `dc_de`, `dc_pe`, and plane objects.
- Integration role: orchestrates display engine, pixel engine, constframe, extdst, and framegen blocks into a working output pipeline per display.
- Risks: many state transitions depend on interrupt-driven completions with 1-second timeout logs; `enable_irq`/`disable_irq` balancing is spread across paths; if framegen FIFO or secondary sync-up misbehaves the code mostly logs and continues.
- Study notes: content and safety streams are both configured on enable; if no plane is active, content is switched to a black constframe so output still works.
