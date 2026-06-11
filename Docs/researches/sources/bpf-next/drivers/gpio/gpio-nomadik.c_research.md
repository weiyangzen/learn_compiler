# Research: sources/bpf-next/drivers/gpio/gpio-nomadik.c

Source group: `group-001312-c67fec4ede56`
Grouped report: `Docs/researches/groups/group-001312-c67fec4ede56_research.md`

## `sources/bpf-next/drivers/gpio/gpio-nomadik.c`
This is the full Nomadik/STA2X11 GPIO controller driver, shared with `pinctrl-nomadik` when present and selectively constrained for the `mobileye,eyeq5-gpio` variant that must not touch alternate-function or wakeup registers. The core object is `struct nmk_gpio_chip`, populated by `nmk_gpio_populate_chip()` with MMIO base, optional clock/reset, bank id, and cached IRQ mask/edge state; probe then wires normal GPIO callbacks, a shared parent IRQ, and the immutable `nmk_irq_chip`. Study it as a banked MMIO GPIO+IRQ driver with clock gating around most accesses and explicit sleepmode/wakeup handling; risk areas are the Mobileye guard paths (`WARN_ON()` on unsupported register usage), the mixed devm/non-devm lifetime rules in populate, and the amount of state mirrored in software (`rimsc`, `fimsc`, wake masks) that must stay coherent with hardware.
