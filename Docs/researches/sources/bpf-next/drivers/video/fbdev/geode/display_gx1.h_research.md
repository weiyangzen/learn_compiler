# Research: sources/bpf-next/drivers/video/fbdev/geode/display_gx1.h

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/display_gx1.h`
Public header for GX1 display support: it declares `gx1_gx_base()`, `gx1_frame_buffer_size()`, and `gx1_dc_ops`, then defines the config I/O, memory-controller, and display-controller register/bitfield constants. Integration role is shared compile-time hardware metadata for `display_gx1.c` and the GX1 framebuffer core. Risk/study note: many registers are aliased/overloaded (`DC_CURSOR_X` vs `DC_V_LINE_CNT`, etc.), so correct use depends entirely on context.
