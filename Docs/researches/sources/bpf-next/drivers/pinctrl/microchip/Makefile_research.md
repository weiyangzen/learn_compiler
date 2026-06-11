# Research: sources/bpf-next/drivers/pinctrl/microchip/Makefile

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/microchip/Makefile`
- Build map for the Microchip pinctrl directory.
- `CONFIG_PINCTRL_PIC64GX` builds `pinctrl-pic64gx-gpio2.o`; `CONFIG_PINCTRL_POLARFIRE_SOC` builds both `pinctrl-mpfs-iomux0.o` and `pinctrl-mpfs-mssio.o`.
- Study note: Polarfire support is intentionally split between an IOMUX selector block and an MSSIO pin-config block.
