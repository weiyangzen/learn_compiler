# Research: sources/bpf-next/include/linux/mfd/wcd934x/wcd934x.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/wcd934x/wcd934x.h`
- Purpose: minimal parent-state header for the WCD934x family.
- Important symbols: `WCD934X_MAX_SUPPLY` and `struct wcd934x_ddata` with bulk regulators, regmap IRQ data, regmap, external clock, device pointer, and IRQ.
- Dependencies/integration: couples regulator, clock, regmap, and Slimbus-facing code around a single shared state object.
- Risks: supply count is fixed at 5 here; actual supply naming/order must match elsewhere because the struct only stores bulk data slots.
- Study notes: this file is intentionally thin; pair it with `registers.h` to understand both state and register ABI.
