# Research: sources/bpf-next/drivers/staging/fbtft/fb_pcd8544.c

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fb_pcd8544.c`
Monochrome Nokia-style PCD8544 driver that treats any nonzero RGB565 pixel as on, packs 84x48 pixels into 6 pages, and reuses the gamma sysfs interface to control LCD contrast. Core hooks are `init_display()`, `write_vmem()`, and `set_gamma()`; module params `tc` and `bs` tune temperature coefficient and bias. Integration is straightforward FBTFT with a 1-byte command bus and small fixed TX buffer.
