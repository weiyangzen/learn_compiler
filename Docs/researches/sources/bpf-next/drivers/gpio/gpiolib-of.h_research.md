# Research: sources/bpf-next/drivers/gpio/gpiolib-of.h

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-of.h`
Purpose: internal header for OF/DT GPIO helpers with `CONFIG_OF_GPIO` stubs.

Important symbols/configuration:
- Public helper set: `of_find_gpio`, `of_gpiochip_add/remove`, `of_gpio_count`, `of_gpiochip_get_lflags`, `of_gpiochip_instance_match`.
- `gpio_of_notifier` exported when OF dynamic support is enabled in implementation.

Dependencies/integration:
- Used by gpiolib core during chip registration and GPIO consumer lookup.
- Build stubs fall back to `-ENOENT`/`0`/`false` depending on API.

Risks:
- Stub behavior differs by function; callers must know whether `0`, `false`, or `-ENOENT` is the “feature absent” signal.

Study notes:
- Good summary of DT-facing internal services.
