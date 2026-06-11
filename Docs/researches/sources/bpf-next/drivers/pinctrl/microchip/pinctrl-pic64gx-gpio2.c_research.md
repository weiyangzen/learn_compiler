# Research: sources/bpf-next/drivers/pinctrl/microchip/pinctrl-pic64gx-gpio2.c

Source group: `group-003012-dfe02a534787`
Grouped report: `Docs/researches/groups/group-003012-dfe02a534787_research.md`

## `sources/bpf-next/drivers/pinctrl/microchip/pinctrl-pic64gx-gpio2.c`
- PIC64GX GPIO2 pinctrl driver for a single mux register where groups switch between GPIO mode and one peripheral function.
- Important symbols: one-register regmap config, `PIC64GX_PINCTRL_GROUP()` which emits paired `gpio_*` and peripheral groups over the same pin set, and `pic64gx_gpio2_functions[]` which exposes `gpio`, `mdio0`, `mdio1`, `spi0`, `can0`, `pcie`, `qspi`, `uart3`, `uart4`, `can1`, and `uart2`.
- Integration is minimal: no pinconf or GPIO chip, only pinctrl/pinmux registration over an MMIO resource. Study note: `set_mux()` blindly applies the selected group’s mask/setting; correctness depends on the pinctrl core only offering function-compatible groups.
