# Research: sources/bpf-next/drivers/gpu/drm/imx/lcdc/imx-lcdc.c

Source group: `group-001701-6c05552eb00f`
Grouped report: `Docs/researches/groups/group-001701-6c05552eb00f_research.md`

## `sources/bpf-next/drivers/gpu/drm/imx/lcdc/imx-lcdc.c`
- Purpose: DRM driver for the older i.MX21/i.MX25 LCDC, implemented as a simple display pipe with a single primary plane.
- Important symbols/config: MMIO register map for LCDC; `imx_lcdc_update_hw_registers()` programs mode timing, pixel format, and framebuffer address; `imx_lcdc_pipe_enable()/disable()/update()/check()` form the display-pipe backend.
- Dependencies: DRM simple-KMS/display-pipe helpers, GEM DMA, bridge discovery, vblank core, DMA addressing, and three clocks (`ipg`, `ahb`, `per`).
- Integration role: self-contained DRM device that attaches one downstream bridge connector and drives scanout directly from DMA memory.
- Risks: hardware lacks an explicit enable bit, so the driver “resets” by clock-cycling at probe; register writes sometimes require PER clock disabled; mode limits are strict (`64..1024`, width multiple of 16).
- Study note: pay attention to the clock sequencing comments; they explain several non-obvious enable/update choices.
