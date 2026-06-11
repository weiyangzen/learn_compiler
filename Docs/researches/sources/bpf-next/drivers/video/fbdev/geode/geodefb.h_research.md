# Research: sources/bpf-next/drivers/video/fbdev/geode/geodefb.h

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/geode/geodefb.h`
Small shared interface header for Geode framebuffer components. It defines the display-controller ops (`set_mode`, `set_palette_reg`), video-controller ops (`set_dclk`, `configure_display`, `blank_display`), and `struct geodefb_par` holding CRT/panel state plus mapped DC/VID register bases. Integration role is the contract between Geode core drivers and chip-specific backends; study note is that it intentionally stays minimal and leaves locking/lifetime policy to the callers.
