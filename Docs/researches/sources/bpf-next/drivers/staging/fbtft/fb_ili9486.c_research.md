# Research: sources/bpf-next/drivers/staging/fbtft/fb_ili9486.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9486.c`
ILI9486 driver following the same sequence-table pattern, tailored to a “PiScreen” style configuration and exposing only rotation through `set_var()`. Important configuration is `WIDTH = 320`, `HEIGHT = 480`, `regwidth = 8`. Study note: the init sequence exits sleep twice, which is visible behavior worth checking against datasheet expectations.
