# Research: sources/bpf-next/drivers/pinctrl/stm32/Kconfig

Source group: `group-003060-a364e7933454`
Grouped report: `Docs/researches/groups/group-003060-a364e7933454_research.md`

## `sources/bpf-next/drivers/pinctrl/stm32/Kconfig`
- Kconfig menu for STM32 pinctrl support, split between a common core `PINCTRL_STM32`, multiple SoC pin databases, and a separate STM32 Hardware Debug Port driver.
- `PINCTRL_STM32` is hidden and pulls in `PINMUX`, `GENERIC_PINCONF`, `GPIOLIB`, `IRQ_DOMAIN_HIERARCHY`, and `MFD_SYSCON`.
- Per-SoC symbols like `PINCTRL_STM32F429`, `...MP157`, `...MP257` select the common core and gate build by `OF`/`HAS_IOMEM`.
- `PINCTRL_STM32_HDP` is separate from the GPIO-bank core: it selects `GPIO_GENERIC` instead of `IRQ_DOMAIN_HIERARCHY`, reflecting its simpler output-only debug-port model.
- Integration role: determines whether the common STM32 core, SoC pin tables, and HDP support are compiled.
- Study note: `PINCTRL_STM32MP257` is tristate, unlike most bool SoC selectors, suggesting modular deployment for newer MP25 support.
