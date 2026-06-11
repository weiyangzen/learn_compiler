# Research: sources/bpf-next/drivers/pinctrl/bcm/Kconfig

Source group: `group-002994-7daea1f0c1bf`
Grouped report: `Docs/researches/groups/group-002994-7daea1f0c1bf_research.md`

## `sources/bpf-next/drivers/pinctrl/bcm/Kconfig`
- Kconfig menu for Broadcom pinctrl/GPIO/mux drivers. It is build-configuration source, not runtime code.
- It defines per-SoC options such as `PINCTRL_BCM281XX`, `PINCTRL_BCM2835`, `PINCTRL_BCM4908`, the BCM63xx family, `PINCTRL_BRCMSTB`, `PINCTRL_IPROC_GPIO`, `PINCTRL_CYGNUS_MUX`, `PINCTRL_NS`, `PINCTRL_NSP_GPIO`, `PINCTRL_NS2_MUX`, and `PINCTRL_NSP_MUX`.
- Important configuration dependencies and selects are visible here: most drivers depend on `OF`, many select `PINMUX`, `PINCONF`, `GENERIC_PINCONF`, and some also select `GPIOLIB`, `GPIOLIB_IRQCHIP`, `REGMAP`, or generic pinctrl helpers like `GENERIC_PINCTRL_GROUPS`.
- Integration role: this file controls whether `drivers/pinctrl/bcm/Makefile` will build each object and documents expected platform/architecture gating (`ARCH_BCM_MOBILE`, `ARCH_BCM_IPROC`, `COMPILE_TEST`, etc.).
- Risks and study notes: symbol coverage in the Makefile exceeds what is shown here (`CONFIG_PINCTRL_BCM2712` appears in the Makefile but not this snippet), so this is only a subset view. For the BCM281xx driver specifically, `PINCTRL_BCM281XX` is a `bool`, meaning it is built-in only, matching the driver’s `builtin_platform_driver_probe()` registration style.
