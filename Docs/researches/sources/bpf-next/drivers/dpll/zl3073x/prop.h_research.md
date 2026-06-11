# Research: sources/bpf-next/drivers/dpll/zl3073x/prop.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/prop.h`
Purpose: declarations for property extraction and the transient `zl3073x_pin_props` container used during pin registration. Important symbols: `struct zl3073x_pin_props`, `zl3073x_prop_dpll_type_get()`, `zl3073x_pin_props_get()/put()`. Integration/risk: memory ownership matters here because DPLL-core property pointers borrow data from this wrapper until registration copies or consumes them.
