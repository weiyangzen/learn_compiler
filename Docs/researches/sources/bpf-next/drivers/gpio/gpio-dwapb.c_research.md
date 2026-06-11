# Research: sources/bpf-next/drivers/gpio/gpio-dwapb.c

Source group: `group-001309-1b51469e10ad`
Grouped report: `Docs/researches/groups/group-001309-1b51469e10ad_research.md`

## `sources/bpf-next/drivers/gpio/gpio-dwapb.c`
Synopsys DesignWare APB GPIO driver with multi-port support, optional ACPI/DT IRQ routing, debounce on port A, shared reset/clock management, and suspend context preservation. `dwapb_gpio` owns an array of `dwapb_gpio_port`, each wrapping a `gpio_generic_chip`; child fwnodes describe `reg`, `ngpios`, optional per-line IRQs, and port A alone gets irqchip wiring and debounce `set_config`. Risks/study: only port A has interrupt/debounce support, ACPI uses a shared top-level IRQ request while OF uses chained parent handlers, and both-edge interrupts are emulated by polarity toggling based on sampled input state.
