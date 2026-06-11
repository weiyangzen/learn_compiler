# Research: sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc_regs.h

Source group: `group-001822-e0fdd4cfdda7`
Grouped report: `Docs/researches/groups/group-001822-e0fdd4cfdda7_research.md`

## `sources/bpf-next/drivers/gpu/drm/verisilicon/vs_crtc_regs.h`
- Purpose: register definitions for display timing, dither, gamma, and display IRQ blocks.
- Important symbols: `VSDC_DISP_HSIZE/VSIZE/HSYNC/VSYNC` plus encoding macros, and IRQ-related `VSDC_DISP_IRQ_STA/EN`.
- Integration role: `vs_crtc.c` programs timing registers through these macros.
- Risks/study notes: the driver currently touches only a subset; dither/gamma definitions are present but unused in this subset.
