# Research: sources/bpf-next/drivers/gpio/gpiolib-acpi.h

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-acpi.h`
Purpose: public internal header for ACPI GPIO helper entry points and quirk hooks.

Important symbols/configuration:
- Core APIs: `acpi_gpiochip_add/remove`, `acpi_gpiochip_request_interrupts/free_interrupts`, `acpi_find_gpio`, `acpi_gpio_count`.
- Deferred IRQ helpers and ignore-list API.
- `CONFIG_ACPI` stubs return inert defaults (`-ENOENT`, `-ENODEV`, no-op).

Dependencies/integration:
- Included by GPIO core/ACPI helper sources.
- Encodes build-time behavior split for non-ACPI kernels.

Risks:
- Some declarations expose list-based helpers (`acpi_gpio_process_deferred_list`) without including list types locally; callers rely on transitive includes.

Study notes:
- Good map of what the rest of gpiolib expects from the ACPI layer.
