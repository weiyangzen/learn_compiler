# Research: sources/bpf-next/drivers/extcon/extcon-gpio.c

Source group: `group-001284-1dfbef13e74a`
Grouped report: `Docs/researches/groups/group-001284-1dfbef13e74a_research.md`

## `sources/bpf-next/drivers/extcon/extcon-gpio.c`
- Purpose: simplest GPIO-backed extcon provider for a single connector state.
- Important symbols: `struct gpio_extcon_data`, delayed work `gpio_extcon_work()`, and `gpio_irq_handler()` which debounces via queued work.
- Integration/deps: GPIO descriptor named `"extcon"`, its derived IRQ, extcon managed allocation/registration, and power-efficient workqueues.
- Risks/study notes: visible code never populates `extcon_id`, `debounce`, or `check_on_resume` from firmware/platform data. `devm_extcon_dev_allocate(dev, &data->extcon_id)` passes a pointer to a single integer as the supported-cable array, so correctness depends on struct layout rather than an explicit `EXTCON_NONE`-terminated list. That and the dead `if (data->extcon_id > EXTCON_NONE)` check make this file worth validating against its bindings/users.
