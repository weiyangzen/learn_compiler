# Research: sources/bpf-next/drivers/gpio/gpio-rc5t583.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-rc5t583.c`
GPIO child driver for the RICOH RC5T583 PMIC, using parent MFD helpers to read `RC5T583_GPIO_MON_IOIN`, write `RC5T583_GPIO_IOOUT`, and control direction/GPIO mode through `IOSEL` and `PGSEL`. Probe fills a sleep-capable gpiochip, optionally honoring `gpio_base` from platform data, and `to_irq()` maps each line into the PMIC’s IRQ space starting at `RC5T583_IRQ_GPIO0`. Integration is simple platform-child gpiolib; one study note is that `free()` unconditionally sets the pin back to the PMIC alternate-function path (`PGSEL` bit set), so release semantics are not “leave as GPIO” by default.
