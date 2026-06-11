# Research: sources/bpf-next/include/video/pxa168fb.h

Source group: `group-003889-eafdebc02d92`
Grouped report: `Docs/researches/groups/group-003889-eafdebc02d92_research.md`

## `sources/bpf-next/include/video/pxa168fb.h`
Purpose: platform and runtime definitions for the Marvell PXA168 framebuffer controller. Important symbols are the pin-mode and dumb-panel lane-allocation enums, buffer pixel-format constants, `DEFAULT_FB_SIZE`, runtime `struct pxa168fb_info`, and platform-config `struct pxa168fb_mach_info` with mode lists, pin wiring, GPIO outputs, polarity flags, and enable state. Dependencies are framebuffer, interrupt, device/clk/MMIO types; integration is board-supplied configuration consumed during probe and panel setup; risks are dense bitfield configuration, a local pixel-format namespace that can be confused with other Marvell display headers, and a hard-coded default buffer size tied to WVGA 32bpp. Study note: the `panel_rbswap`, `active`, and dumb-mode wiring fields are the highest-leverage configuration points.
