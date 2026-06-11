# Research: sources/bpf-next/drivers/staging/fbtft/fb_ili9340.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_ili9340.c`
Compact ILI9340 driver with an Adafruit-derived init script and simple `set_var()` that maps rotation into `MADCTL` bits plus `par->bgr`. It is a conventional `regwidth = 8` FBTFT controller binding. Main study point is the hard-coded gamma/power sequence rather than any novel transport logic.
