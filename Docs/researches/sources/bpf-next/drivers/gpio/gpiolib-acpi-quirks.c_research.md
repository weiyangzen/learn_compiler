# Research: sources/bpf-next/drivers/gpio/gpiolib-acpi-quirks.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-acpi-quirks.c`
Purpose: centralizes ACPI GPIO quirk policy, module parameters, and deferred `_AEI` IRQ registration timing.

Important symbols/configuration:
- Module params: `run_edge_events_on_boot`, `ignore_wake`, `ignore_interrupt`.
- Deferred IRQ list: `acpi_gpio_add_to_deferred_list()`, `acpi_gpio_remove_from_deferred_list()`, `acpi_gpio_handle_deferred_request_irqs()`.
- Quirk matching: `gpiolib_acpi_quirks[]` DMI table feeding `acpi_gpio_setup_params()`.

Dependencies/integration:
- Consumed by `gpiolib-acpi-core.c` for boot-edge triggering and per-controller/pin ignore decisions.
- Uses DMI matching and initcall ordering (`postcore_initcall`, `late_initcall_sync`) to apply system-specific behavior before/after GPIO chip init.

Risks:
- Ignore lists are string-parsed at runtime with `simple_strtoul`; malformed values only log once and then silently disable intended filtering.
- Deferred IRQ registration changes ordering semantics for built-in drivers; bugs here affect event-vs-OpRegion races at boot.
- DMI quirks are static/manual and can easily lag new broken firmware variants.

Study notes:
- The DMI table documents real firmware pathologies: spurious wakeups, bogus event handlers, floating pins.
- `run_edge_events_on_boot = -1` means “auto”, resolved by DMI quirk presence.
