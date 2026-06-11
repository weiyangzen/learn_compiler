# Research: sources/bpf-next/drivers/staging/fbtft/fb_st7735r.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_st7735r.c`
ST7735R driver using a sequence-table init, two 16-entry gamma curves, and standard MIPI `MADCTL` rotation handling. It is representative of the simpler FBTFT color-panel drivers where most complexity is the initialization data. Study note: the default init explicitly exits invert mode before enabling display.
