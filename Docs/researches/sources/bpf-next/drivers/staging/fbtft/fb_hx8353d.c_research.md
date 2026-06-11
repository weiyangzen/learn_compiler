# Research: sources/bpf-next/drivers/staging/fbtft/fb_hx8353d.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_hx8353d.c`
HX8353D driver that initializes through extended command mode, sets an RGB LUT, and programs one 19-entry gamma curve directly into register `0xE0`. Core hooks are `init_display()`, `set_var()`, and `set_gamma()`; dependencies are FBTFT and MIPI DCS constants. Study note: display geometry is `128x160`, not obvious from controller family naming.
