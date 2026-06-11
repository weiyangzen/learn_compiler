# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_regs.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_regs.h`
- Purpose: LCDC register definitions plus MMIO helper accessors for tilcdc.
- Important symbols/config: status/IRQ bits, DMA control, raster timing/control, revision-2 interrupt and clock registers, and helpers like `tilcdc_write()`, `tilcdc_write64()`, `tilcdc_read_irqstatus()`, and `tilcdc_clear_irqstatus()`.
- Dependencies/integration: used throughout tilcdc CRTC/driver code; `tilcdc_irqstatus_reg()` hides rev1 vs rev2 differences.
- Risks/study notes: the `tilcdc_write64()` fast path relies on platform/compiler properties to keep base+ceiling writes atomic enough; rev-specific register semantics are mixed into common helpers.
