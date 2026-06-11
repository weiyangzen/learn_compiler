# Research: sources/bpf-next/include/linux/gpio/machine.h

Source group: `group-003760-d2bbe930043e`
Grouped report: `Docs/researches/groups/group-003760-d2bbe930043e_research.md`

## `sources/bpf-next/include/linux/gpio/machine.h`
- Purpose: platform-data GPIO lookup table API for binding consumers to GPIO providers without firmware descriptions.
- Important symbols/config: `enum gpio_lookup_flags` encodes polarity, open-drain/source, persistence, pull settings; `struct gpiod_lookup` and flexible-array `struct gpiod_lookup_table`; helper macros `GPIO_LOOKUP_SINGLE`, `GPIO_LOOKUP`, `GPIO_LOOKUP_IDX`.
- Dependencies/integration: integrates with gpiolib core via `gpiod_add_lookup_table(s)` / `gpiod_remove_lookup_table()`, stubbed out when `CONFIG_GPIOLIB` is off.
- Risks: `key` may be chip label or line name, and line names are explicitly not globally unique; ambiguity resolution is “first match found”.
- Study notes: this is pure registration metadata, not GPIO I/O; useful for studying legacy board files and non-DT/ACPI systems.
