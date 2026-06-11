# Research: sources/bpf-next/drivers/dpll/zl3073x/prop.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/prop.c`
Purpose: derive DPLL pin properties from live hardware state plus optional firmware-node metadata. Important symbols: `zl3073x_pin_props_get()/put()`, `zl3073x_pin_check_freq()`, firmware node lookup under `"input-pins"`/`"output-pins"`, package-label generation, supported-frequency filtering, and `zl3073x_prop_dpll_type_get()`. Integration/risk: bridges DT/ACPI description into kernel DPLL registration; unsupported firmware metadata is mostly warned-and-ignored, so misdescribed platforms may still probe but expose incomplete or surprising pin capabilities.
