# Research: sources/bpf-next/drivers/staging/fbtft/fb_ili9325.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9325.c`
ILI9325 driver similar to `fb_ili9320.c` but parameterized with module params (`bt`, `vc`, `vrh`, `vdv`, `vcm`) that tune power and VCOM voltages before the init sequence. It depends on FBTFT and kernel module-param infrastructure. Study notes: the comment block documents the electrical assumptions explicitly; the runtime masks those params down to controller field widths before programming.
