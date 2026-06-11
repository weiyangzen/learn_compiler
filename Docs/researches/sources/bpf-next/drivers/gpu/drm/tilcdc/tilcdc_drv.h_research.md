# Research: sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_drv.h

Source group: `group-001814-7f134f8ca6a4`
Grouped report: `Docs/researches/groups/group-001814-7f134f8ca6a4_research.md`

## `sources/bpf-next/drivers/gpu/drm/tilcdc/tilcdc_drv.h`
- Purpose: shared private definitions for tilcdc.
- Important symbols/config: `struct tilcdc_drm_private` stores MMIO, clock, revision, mode limits, format list, workqueue, single CRTC/encoder/connector pointers, and IRQ state; default bandwidth/pixelclock/max-width macros encode key policy.
- Dependencies/integration: included by all tilcdc sources and by `tilcdc_regs.h` helper accessors.
- Risks/study notes: this driver is architecturally single-pipeline; many files assume exactly one CRTC and one encoder/connector.
