# Research: sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.c

Source group: `group-001613-80a06ad0f601`
Grouped report: `Docs/researches/groups/group-001613-80a06ad0f601_research.md`

## `sources/bpf-next/drivers/gpu/drm/atmel-hlcdc/atmel_hlcdc_dc.c`
- Purpose: top-level DRM driver/device glue for Atmel HLCDC, plus SoC-specific capability tables and IRQ/modeset lifecycle.
- Important symbols: many `static const struct atmel_hlcdc_dc_desc` / `layer_desc` tables keyed by compatible string; `atmel_hlcdc_dc_mode_valid()` validates porch/pulse widths; `atmel_hlcdc_dc_irq_handler()` routes SOF and per-layer IRQs; `atmel_hlcdc_dc_load()` / `_unload()` manage clocks, PM, vblank, modeset init, and IRQs.
- Dependencies: platform driver framework, MFD-provided `struct atmel_hlcdc`, DRM GEM DMA/fbdev helpers, plane/CRTC/output creation helpers from sibling files.
- Integration role: binds DT-compatible hardware variants to one DRM driver with per-SoC register layouts and capabilities.
- Risks: suspend/resume path stores atomic state and IMR but does not show extra error recovery if clock enable fails; `mode_valid()` uses `max_spw` for both H/V sync length checks, which is intentional here but easy to misread; capability tables are large and manual.
- Study notes: this file is the capability matrix for the family; most behavioral variation is driven by `dc->desc` and the `ops` vtable.
