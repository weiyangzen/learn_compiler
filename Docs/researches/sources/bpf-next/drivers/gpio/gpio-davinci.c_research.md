# Research: sources/bpf-next/drivers/gpio/gpio-davinci.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-davinci.c`
Large TI DaVinci/Keystone GPIO controller with banked MMIO GPIO, two different IRQ topologies (unbanked direct IRQs vs banked demux), and suspend/resume context save. Core state sits in `davinci_gpio_controller`; probe reads `ti,ngpio` and `ti,davinci-gpio-unbanked`, maps up to five 32-bit register banks, and installs either a legacy irqdomain or direct parent IRQ programming. Study notes: this file is integration-heavy around clocks, irqchip selection, and PM; visible risks include complex parent-IRQ mutation paths and `davinci_gpio_save_context()` only clearing `intstat` for the last iterated bank.
