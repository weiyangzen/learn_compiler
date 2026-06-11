# Research: sources/bpf-next/drivers/gpio/gpio-hlwd.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-hlwd.c`
- Purpose: Nintendo Wii Hollywood GPIO driver using big-endian generic GPIO registers and emulated edge interrupts over level-triggered hardware.
- Important symbols/configuration: `struct hlwd_gpio`; `HW_GPIOB_*` register bank is used exclusively; `hlwd_gpio_irq_setup_emulation()` flips trigger level to emulate rising/falling/both edges; `GPIO_GENERIC_BIG_ENDIAN_BYTE_ORDER` is set in generic-chip config.
- Dependencies/integration: OF-only platform driver (`nintendo,hollywood-gpio`); optional interrupt support is enabled only if DT has `interrupt-controller`; uses `gpio_generic_chip_init()` and chained parent IRQ handling.
- Risks/study notes: driver writes `HW_GPIO_OWNER = 0xffffffff` before generic init, so ownership side effects are fundamental; edge IRQ emulation depends on lock-protected read/modify/write of interrupt-level registers; probe defaults `ngpios` to 32 if property missing.
