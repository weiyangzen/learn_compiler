# Research: sources/bpf-next/drivers/video/fbdev/gbefb.c

Source group: `group-003484-865bbd12fc7b`
Grouped report: `Docs/researches/groups/group-003484-865bbd12fc7b_research.md`

## `sources/bpf-next/drivers/video/fbdev/gbefb.c`
SGI O2 GBE framebuffer driver with explicit control over dotclock/pixel counter/DMA state, timing synthesis, flat-panel vs CRT setup, palette loading, and a custom tile-table scheme that fakes linear framebuffer layout over hardware tiles. Important symbols are `struct gbefb_par`, `compute_gbe_timing()`, `gbe_set_timing_info()`, `gbefb_set_par()`, `gbefb_check_var()`, and `gbefb_mmap()`, plus global state for framebuffer memory, tiles, palette, and device revision. Integration role is a singleton platform driver with sysfs `size`/`revision`; visible risks are the extensive global state (not multi-device friendly) and the documented linearization limitation for some geometries, especially 800x600x8.
