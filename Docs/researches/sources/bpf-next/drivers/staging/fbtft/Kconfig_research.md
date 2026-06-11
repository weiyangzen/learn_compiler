# Research: sources/bpf-next/drivers/staging/fbtft/Kconfig

Source group: `group-003315-9606e8abda36`
Grouped report: `Docs/researches/groups/group-003315-9606e8abda36_research.md`

## `sources/bpf-next/drivers/staging/fbtft/Kconfig`
Defines the `FB_TFT` staging menu plus a large set of per-controller tristates. Shared gating is `FB && SPI && BACKLIGHT_CLASS_DEVICE` with `FB_BACKLIGHT` and deferred sysmem helpers selected. The file is purely configuration, but it defines the driver surface area and which controller files in this subset are selectable.
