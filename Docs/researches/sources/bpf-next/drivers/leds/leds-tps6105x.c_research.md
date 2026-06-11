# Research: sources/bpf-next/drivers/leds/leds-tps6105x.c

Source group: `group-002067-972d489a4557`
Grouped report: `Docs/researches/groups/group-002067-972d489a4557_research.md`

## `sources/bpf-next/drivers/leds/leds-tps6105x.c`
Purpose: torch-mode LED class wrapper for the TPS6105x MFD.

Important symbols/configuration: `tps6105x_brightness_set()` writes `TPS6105X_REG0_TORCHC` bits in register 0. Probe requires the parent platform data mode to be `TPS6105X_MODE_TORCH`, sets the chip into torch mode, and registers one LED with default label `:torch`.

Dependencies/integration: parent MFD supplies `struct tps6105x`, its `regmap`, and platform data; the first child fwnode of the parent is adopted for LED naming if present.

Risks/study notes: only one child fwnode is consumed, so extra child nodes are ignored here. This file is a thin mode-specific frontend; flash/other device modes are explicitly rejected.
