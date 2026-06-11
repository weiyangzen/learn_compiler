# Research: sources/bpf-next/drivers/video/fbdev/geode/display_gx.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/display_gx.c`
Display-controller backend for Geode GX. `gx_frame_buffer_size()` derives VRAM size either from GLIU MSRs or VSA II virtual registers, `gx_line_delta()` enforces 8-byte pitch alignment, `gx_set_mode()` reprograms the DC timing/pixel format/pitch registers, and `gx_set_hw_palette_reg()` writes RGB888 palette entries. Dependencies are `gxfb.h`, CS5535/VSA detection, MSR access, and external helpers such as `read_dc()`, `write_dc()`, `gx_set_dclk_frequency()`, and `gx_configure_display()`; study note is that 32bpp uses the hardware’s “24bpp + PALB” mode encoding.
