# Research: sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_service.h

Source group: `group-001421-f9a7a742f5e0`
Grouped report: `Docs/researches/groups/group-001421-f9a7a742f5e0_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/gpio/gpio_service.h`
Header defining `struct gpio_service` and the private open/close/lock helpers used across the GPIO subsystem. The struct embeds both `hw_translate` and `hw_factory`, making it the state object that ties version-specific backends to public GPIO operations.
