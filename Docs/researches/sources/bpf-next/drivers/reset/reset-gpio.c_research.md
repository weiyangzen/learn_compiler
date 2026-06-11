# Research: sources/bpf-next/drivers/reset/reset-gpio.c

Source group: `group-003139-9014da6a8851`
Grouped report: `Docs/researches/groups/group-003139-9014da6a8851_research.md`

## `sources/bpf-next/drivers/reset/reset-gpio.c`
Purpose: Generic one-line reset controller backed by a GPIO descriptor, typically synthesized by the core’s reset-gpio fallback path.

Important symbols/configuration: Probe acquires `"reset"` GPIO as `GPIOD_OUT_HIGH`; assert/deassert/status map directly to GPIO value 1/0/read; `fwnode_reset_n_cells = 2` mirrors GPIO specifiers even though only `args[0]` is returned by `reset_gpio_fwnode_xlate()`.

Dependencies/integration: Auxiliary driver named `reset.gpio`; expected to be created dynamically by `core.c` rather than directly from DT.

Risks/study notes: The controller exposes `nr_resets = 1` regardless of the GPIO specifier contents, so the second cell is metadata only. Initial output-high means reset starts asserted unless the GPIO consumer flags invert it.
