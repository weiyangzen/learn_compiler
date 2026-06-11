# Research: sources/bpf-next/drivers/staging/fbtft/fb_s6d02a1.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_s6d02a1.c`
S6D02A1 driver using a long sequence-table init and a small `set_var()` that maps rotation/BGR into `MADCTL`. It fits the common FBTFT pattern with `128x160` geometry and no custom framebuffer packing. Study note: most controller behavior is data-driven in `default_init_sequence[]`.
