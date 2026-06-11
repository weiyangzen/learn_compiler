# Research: sources/bpf-next/drivers/staging/fbtft/fb_tinylcd.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_tinylcd.c`
Custom Tinylcd driver with a compact controller-specific init script and rotation implemented by changing both gate-scan (`0xB6`) and `MADCTL`. It is otherwise a simple FBTFT color-panel binding. Study note: it uses `fsleep(250)` after sleep exit, unlike most peers’ `mdelay/msleep`.
