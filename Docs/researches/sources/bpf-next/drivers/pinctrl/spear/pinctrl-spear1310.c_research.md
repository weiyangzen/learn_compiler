# Research: sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear1310.c

Source group: `group-003059-502c3b2678d1`
Grouped report: `Docs/researches/groups/group-003059-502c3b2678d1_research.md`

## `sources/bpf-next/drivers/pinctrl/spear/pinctrl-spear1310.c`
- Purpose: SoC-specific SPEAr1310 pinmux description. It enumerates pins, register bitfields, `spear_pingroup`/`spear_function` objects for many peripherals, then exposes them through `spear1310_machdata` to `spear_pinctrl_probe()`.
- Important symbols/config: `PAD_FUNCTION_EN_{0,1,2}` and `PAD_DIRECTION_SEL_{0,1,2}` drive most mux state; `PERIP_CFG` selects shared MCIF mode (`sdhci`/`cf`/`xd`); `PCIE_SATA_CFG` switches fixed-part PCIe/SATA lanes; grouped masks like `PMX_GMII_MASK`, `PMX_NAND8BIT_*`, `PMX_RGMII_REG*` encode cross-register conflicts.
- Dependencies/integration: Depends on generic SPEAr pinctrl types/macros from `pinctrl-spear.h`; registers as `st,spear1310-pinmux`; `modes_supported = false`, so routing is expressed purely as mux register programs plus optional GPIO pingroups built with `DEFINE_2_MUXREG`/`GPIO_PINGROUP`.
- Risks/study notes: This file is largely table-driven, so naming integrity matters. Visible hazards include `i2c3_unction` typo, `touch_xy` GPIO metadata using `PAD_FUNCTION_EN_1` while the actual function uses `PAD_FUNCTION_EN_2`, and several “disable competing function” groups where `.val = 0` means enabling the target by clearing another function’s bit. PCIe/SATA pingroups also have no explicit `.pins`, indicating logical/fixed-part muxes rather than ordinary pad groups.
