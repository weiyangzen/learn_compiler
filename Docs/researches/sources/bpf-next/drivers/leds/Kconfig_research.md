# Research: sources/bpf-next/drivers/leds/Kconfig

Source group: `group-002063-403e294f3d20`
Grouped report: `Docs/researches/groups/group-002063-403e294f3d20_research.md`

## `sources/bpf-next/drivers/leds/Kconfig`
- Purpose: top-level feature map for the LED subsystem. It gates the core (`NEW_LEDS`, `LEDS_CLASS`, flash and multicolor classes), test coverage (`LEDS_KUNIT_TEST`), generic helpers (`LEDS_GPIO_REGISTER`, `LEDS_EXPRESSWIRE`), and a large catalog of platform/device drivers.
- Important symbols/configuration: `NEW_LEDS` is the master menu; most drivers depend on `LEDS_CLASS`, while flash and RGB stacks additionally depend on `LEDS_CLASS_FLASH` or `LEDS_CLASS_MULTICOLOR`. Several options force built-in semantics (`LEDS_GPIO_REGISTER`, `LEDS_COBALT_RAQ`, `LEDS_SYSCON`) because exported helpers or arch integration cannot be modular.
- Dependencies/integration: many entries bind LED support to specific buses (`I2C`, `SPI`, `PWM`), MFD parents, DT (`OF`), GPIO, or architecture symbols. The file also pulls in submenus via `source "drivers/leds/blink/Kconfig"`, `flash/Kconfig`, `rgb/Kconfig`, `trigger/Kconfig`, and `simatic/Kconfig`.
- Risks/study notes: this file defines composition rules more than behavior; notable for cross-subsystem glue such as `LEDS_EXPRESSWIRE` being intentionally independent of `NEW_LEDS`, and for policies like `select LEDS_TRIGGERS` that silently expand runtime behavior. There is also a naming mismatch visible here vs the main Makefile: Kconfig declares `LEDS_OSRAM_AMS_AS3668`, while the Makefile uses `CONFIG_LEDS_AS3668`.
