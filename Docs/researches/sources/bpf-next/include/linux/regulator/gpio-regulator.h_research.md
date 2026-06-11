# Research: sources/bpf-next/include/linux/regulator/gpio-regulator.h

Source group: `group-003806-dfad2a687614`
Grouped report: `Docs/researches/groups/group-003806-dfad2a687614_research.md`

## `sources/bpf-next/include/linux/regulator/gpio-regulator.h`
Purpose: platform-data API for regulators whose voltage/current selection is driven by GPIO combinations. It defines per-state GPIO bitfields and overall regulator wiring/configuration.

Important symbols/config: `struct gpio_regulator_state` maps a value to a GPIO bitfield, while `struct gpio_regulator_config` defines supply names, boot enable state, GPIO flags/count, list of states, regulator type, and init data. Uses `enum regulator_type` from the provider framework.

Risks/study notes: the `gpios` field is positional bit encoding, so order of GPIOs in the owning driver/platform setup is part of the ABI.
