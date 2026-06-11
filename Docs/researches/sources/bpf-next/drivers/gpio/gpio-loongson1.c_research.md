# Research: sources/bpf-next/drivers/gpio/gpio-loongson1.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-loongson1.c`
- Purpose: Loongson-1 SoC GPIO controller using generic GPIO MMIO helpers plus request/free hooks to program pin mux ownership.
- Important symbols/configuration: request sets `GPIO_CFG` bit, free clears it; generic-chip config maps `GPIO_DATA`, `GPIO_OUTPUT`, and `GPIO_DIR`; `ngpio` is deliberately set to `0` so gpiolib derives actual line count from firmware `ngpios`.
- Dependencies/integration: OF platform driver (`loongson,ls1x-gpio`); uses one MMIO resource and `gpio_generic_chip_init()`.
- Risks/study notes: `request()`/`free()` mutate shared `GPIO_CFG`, so mux ownership is tightly coupled to gpio reservation; no explicit IRQ support; probe reports final pin count only after gpiochip registration.
