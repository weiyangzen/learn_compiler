# Research: sources/bpf-next/drivers/pinctrl/microchip/Kconfig

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/microchip/Kconfig`
- Adds two Microchip pinctrl build options: `PINCTRL_PIC64GX` and `PINCTRL_POLARFIRE_SOC`.
- `PINCTRL_PIC64GX` selects `GENERIC_PINCONF` and `REGMAP_MMIO`; `PINCTRL_POLARFIRE_SOC` selects `GENERIC_PINCTRL`. Both depend on `OF` and either the Microchip architecture or `COMPILE_TEST`.
- Integration role is straightforward feature gating for the driver objects built in the sibling `Makefile`.
