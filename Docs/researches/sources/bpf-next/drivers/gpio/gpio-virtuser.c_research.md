# Research: sources/bpf-next/drivers/gpio/gpio-virtuser.c

Source group: `group-001315-2ab8f0263533`
Grouped report: `Docs/researches/groups/group-001315-2ab8f0263533_research.md`

## `sources/bpf-next/drivers/gpio/gpio-virtuser.c`
- Purpose: configurable “virtual GPIO consumer” that requests GPIOs and exposes debugfs/configfs interfaces to inspect and manipulate them.
- Important symbols/config: debugfs per-line/per-array attributes (`direction`, `value`, `debounce`, `consumer`, `interrupts`, atomic variants); configfs hierarchy models devices, lookup groups, and lookup entries that become a `gpiod_lookup_table` plus software node.
- Dependencies: gpiolib consumer API, debugfs, configfs, platform devices, software fwnodes, `irq_work` for atomic-context helpers, and extensive use of cleanup/guard helpers.
- Integration role: `gpio_virtuser_probe()` requests GPIO arrays by IDs from OF properties or software-node property `gpio-virtuser,ids`; configfs activation creates a synthetic platform device named `gpio-virtuser` plus lookup table so the same probe path can bind.
- Risks/study notes: large surface area and many state machines; “atomic” debugfs operations are implemented by queuing `irq_work` and waiting synchronously; IRQ enable/disable in debugfs uses `request_threaded_irq()`/`free_irq()` keyed by an atomic irq slot; configfs mutability is blocked while a device is live via `configfs_depend_item_unlocked()`.
