# Research: sources/bpf-next/drivers/gpio/gpio-xgene.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-xgene.c`
- Purpose: basic memory-mapped GPIO driver for the main X-Gene GPIO controller, with suspend/resume register save/restore.
- Important symbols/config: 3 banks × 16 GPIOs; `GPIO_SET_DR_OFFSET` register packs direction bits in low half and output data bits in upper half; `set_dr_val[]` caches bank state over suspend.
- Dependencies: platform MMIO resource, spinlock for RMW on `GPIO_SET_DR_OFFSET`, PM ops via `DEFINE_SIMPLE_DEV_PM_OPS`.
- Integration role: probe maps registers, fills a 48-line gpiochip with get/set/direction ops, stores driver data, and registers with gpiolib; built-in platform driver with OF/ACPI match.
- Risks/study notes: no IRQ support; driver assumes all three banks exist; `xgene_gpio_set()` returns `int` even though gpiolib `.set` is usually `void` in older code patterns, so this file reflects an int-returning callback style in this tree.
