# Research: sources/bpf-next/drivers/video/fbdev/geode/gxfb.h

Source group: `group-003485-c1d034407d7f`
Grouped report: `Docs/researches/groups/group-003485-c1d034407d7f_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/gxfb.h`
- Hardware contract header for Geode GX fbdev: defines `struct gxfb_par`, register counts/state-save buffers, MSR bitfields, and typed accessors for GP/DC/VP/FP register blocks.
- Important symbols are the register enums (`gp_registers`, `dc_registers`, `vp_registers`, `fp_registers`) and mode/power helpers declared for implementation elsewhere (`gx_set_mode`, `gx_blank_display`, `gx_powerdown`, `gx_powerup`); `gx_line_delta()` and `gx_frame_buffer_size()` are core sizing helpers used by the driver.
- Study note: VP/FP register spaces are treated as 64-bit spaced but only low 32 bits are accessed/restored; that assumption is documented here and shapes suspend/resume code.
