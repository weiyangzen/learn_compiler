# Research: sources/bpf-next/drivers/staging/fbtft/fb_tls8204.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_tls8204.c`
TLS8204 monochrome driver structurally similar to `fb_pcd8544.c`, with small command helpers, row-wise framebuffer packing, and gamma reused as contrast. It adds a `bs` module param for bias tuning and writes each row separately after repositioning the RAM pointer. Integration is pure FBTFT with `backlight = 1`.
