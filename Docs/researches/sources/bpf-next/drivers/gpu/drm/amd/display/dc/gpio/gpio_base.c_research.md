# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_base.c

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_base.c`
Purpose: top-level GPIO object API: open/close, get/set value, change mode, config, sync-source lookup, creation, and destruction. Important symbols are `dal_gpio_create()`, `dal_gpio_destroy()`, `dal_gpio_get_pin_info()`, and the `switch`es that dispatch into `gpio_service->factory`/`translate`; integration role is to bridge public `struct gpio` handles to ASIC-specific `hw_*` containers. Risks/study points: generic callbacks are called without NULL checks, so unsupported generic backends rely on higher layers never creating them; sync/GSL objects are not instantiated even though enums exist; and `dal_gpio_get_sync_source()` only maps a subset of HPD/generic enums.
