# Research: sources/bpf-next/drivers/gpio/gpiolib-acpi-core.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-acpi-core.c`
Purpose: main ACPI-to-gpiolib bridge for GPIO discovery, ACPI event IRQ hookup, OpRegion handling, and driver GPIO mapping. It translates ACPI `GpioIo`/`GpioInt` resources and `_DSD` references into `gpio_desc`/IRQ usage.

Important symbols/configuration:
- `struct acpi_gpio_chip`, `acpi_gpiochip_add/remove()`: per-chip ACPI state attached via `acpi_attach_data()`.
- `struct acpi_gpio_event`, `acpi_gpiochip_request_interrupts()/free_interrupts()`: discovers `_AEI` resources, binds `_Exx/_Lxx` or `_EVT` handlers, requests IRQs, optionally wake-enables them.
- `acpi_find_gpio()`, `acpi_dev_gpio_irq_wake_get_by()`, `acpi_gpio_count()`: public lookup/count APIs used by generic GPIO consumer paths.
- `acpi_gpio_adr_space_handler()`: ACPI GPIO OpRegion backend, caching requested descriptors in `conns`.
- Driver mapping support: `acpi_dev_add_driver_gpios()`, `devm_acpi_dev_add_driver_gpios()`.

Dependencies/integration:
- Heavy ACPICA integration: `acpi_walk_resources`, `_CRS`, `_DSD`, OpRegion address-space handlers, ACPI wake flags.
- Uses gpiolib descriptor APIs, IRQ APIs, pin debounce config, firmware-node helpers.
- Depends on quirks/deferred IRQ logic from `gpiolib-acpi-quirks.c` and declarations in `gpiolib-acpi.h`.

Risks:
- Descriptor lifetime has explicit FIXME comments in `acpi_get_gpiod()`; returned desc outlives temporary `gpio_device` ref.
- Event setup ignores many failures by returning `AE_OK`, so firmware issues degrade silently except for logs.
- Flag override behavior is subtle: firmware IoRestriction may override caller flags unless `ACPI_GPIO_QUIRK_NO_IO_RESTRICTION`.
- OpRegion shared/event borrowing logic is complex and concurrency-sensitive around `conns`/`events`.

Study notes:
- Trace lookup flow: `_DSD` property lookup -> `fwnode_reference_args` -> `_CRS` resource lookup -> `gpio_desc`.
- `_CRS` fallback is intentionally disabled when ACPI properties or driver mappings exist.
- Debounce values are ACPI hundredths of milliseconds, converted to microseconds by `* 10`.
