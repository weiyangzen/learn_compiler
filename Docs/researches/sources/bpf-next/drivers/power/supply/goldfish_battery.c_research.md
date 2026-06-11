# Research: sources/bpf-next/drivers/power/supply/goldfish_battery.c

Source group: `group-003105-f926060856c1`
Grouped report: `Docs/researches/groups/group-003105-f926060856c1_research.md`

## `sources/bpf-next/drivers/power/supply/goldfish_battery.c`
- Emulator-facing MMIO driver for Goldfish that exposes one battery supply and one AC supply backed directly by memory-mapped registers and a shared interrupt.
- The implementation is intentionally thin: property getters just read fixed offsets like `BATTERY_STATUS`, `BATTERY_CAPACITY`, `BATTERY_VOLTAGE_MAX`, and the IRQ handler reads `BATTERY_INT_STATUS` to both acknowledge interrupt bits and trigger `power_supply_changed()` for the battery and/or AC supplies.
- Integration requires a memory resource plus IRQ and supports both OF and ACPI enumeration; risks are minimal validation or caching of emulator-provided values, no synchronization around ordinary property reads, and reliance on the emulator contract that reading interrupt status also clears it.
