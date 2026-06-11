# Research: sources/bpf-next/drivers/staging/fbtft/fb_ili9163.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9163.c`
ILI9163 driver with an init sequence tailored to known 128x128 modules that really expose 128x160 controller memory, handled through `__OFFSET` in `set_addr_win()`. It uses MIPI DCS for sleep/pixel-format/address mode and optional compile-time gamma adjustment guarded by `GAMMA_ADJ`. Study notes: rotation logic is asymmetric because of the module wiring quirk, and `set_var()` will coerce unexpected rotation values back to `0`.
