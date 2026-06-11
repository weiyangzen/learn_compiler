# Research: sources/bpf-next/drivers/gpu/drm/kmb/kmb_regs.h

Source group: `group-001702-f06d6836f067`
Grouped report: `Docs/researches/groups/group-001702-f06d6836f067_research.md`

## `sources/bpf-next/drivers/gpu/drm/kmb/kmb_regs.h`
Purpose: raw register/bitfield definitions for KMB LCD and MIPI/DPHY hardware. Important symbols: `LCD_CONTROL` and layer DMA/config blocks, output format/timing registers, interrupt bits, MIPI TX timing/fifo/test-pattern registers, DPHY init/test/lock registers, and MSSCAM syscon routing constants. Integration role: this is the hardware ABI consumed by every KMB C file. Risks/study notes: large macro surface with derived-offset macros and helper macros; correctness here is critical. Good study approach is to map sections to the code paths in `kmb_plane.c`, `kmb_crtc.c`, and `kmb_dsi.c`.
