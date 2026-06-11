# Research: sources/bpf-next/drivers/gpio/gpiolib-shared.c

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-shared.c`
Purpose: implements shared-GPIO infrastructure by scanning firmware for multiply-referenced GPIOs, creating auxiliary proxy devices/lookups, and providing shared-descriptor acquisition.

Important symbols/configuration:
- Discovery state: `struct gpio_shared_entry` (one pin), `struct gpio_shared_ref` (one consumer reference), global `gpio_shared_list`.
- OF scan path: `gpio_shared_of_scan()` / `gpio_shared_of_traverse()`.
- Proxy infrastructure: `gpio_shared_make_adev()`, `gpio_shared_add_proxy_lookup()`, special reset-gpio handling via `gpio_shared_setup_reset_proxy()` and `gpio_shared_dev_is_reset_gpio()`.
- Chip integration: `gpiochip_setup_shared()`, `gpio_device_teardown_shared()`.
- Shared descriptor lifecycle: `gpiod_shared_desc_create()`, `devm_gpiod_shared_get()`, `gpio_shared_release()`.

Dependencies/integration:
- Depends on OF scanning, auxiliary bus, lookup tables (`gpiod_lookup_table`), firmware nodes, and core descriptor request/commit paths.
- Header/API suggests broader subsystem support, but this implementation currently only scans OF.
- Uses `postcore_initcall(gpio_shared_init)` to precompute shared pins before chip setup.

Risks:
- New/complex subsystem with global mutable state, custom proxy devices, and cross-device lookup injection.
- OF scan intentionally ignores many nonstandard GPIO naming quirks; shared-GPIO support may miss legacy bindings.
- `entry->index = count` looks suspicious: stored “index in property value array” is assigned total count, not loop index `i`; if used later this may be wrong, though it is not consumed in visible code.
- Shared pin reservation happens by force-requesting the descriptor as `"shared"`, which may interact subtly with normal ownership paths.

Study notes:
- Conceptual model: detect duplicated firmware references, hide the real line behind proxy devices, then let consumers acquire a coordinated `gpio_shared_desc`.
- Reset-gpio support is a special-case compatibility path for dynamically created auxiliary reset devices.
