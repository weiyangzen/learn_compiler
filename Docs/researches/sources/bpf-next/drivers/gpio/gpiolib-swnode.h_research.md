# Research: sources/bpf-next/drivers/gpio/gpiolib-swnode.h

Source group: `group-001316-32c25ca494de`
Grouped report: `Docs/researches/groups/group-001316-32c25ca494de_research.md`

## `sources/bpf-next/drivers/gpio/gpiolib-swnode.h`
Purpose: internal header for software-node GPIO lookup/count functions.

Important symbols/configuration:
- `swnode_find_gpio()`
- `swnode_gpio_count()`

Dependencies/integration:
- Small adapter layer used by generic gpiod firmware-node lookup code.

Risks:
- None beyond propagation of the implementation’s deferred-probe and native-flag assumptions.

Study notes:
- Minimal surface; mainly a signpost to the implementation.
