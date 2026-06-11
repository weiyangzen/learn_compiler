# Research: sources/bpf-next/include/linux/platform_data/video-pxafb.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/video-pxafb.h`
Purpose: large PXA framebuffer machine-data header for parallel and smart-panel LCDs. Key symbols: numerous `LCD_*` connection/timing macros, `struct pxafb_mode_info`, `struct pxafb_mach_info`, smart-panel command macros, and optional smart-panel queue/flush APIs. Depends on `fb.h`; integration role is fully specifying display timings, bus type, controller registers, memory size, and backlight/LCD power callbacks. Risks/study: this header contains both configuration schema and userspace-visible-style command encodings for smart panels, so it is central to legacy PXA display bringup.
