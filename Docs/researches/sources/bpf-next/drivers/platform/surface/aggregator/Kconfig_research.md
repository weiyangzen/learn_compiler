# Research: sources/bpf-next/drivers/platform/surface/aggregator/Kconfig

Source group: `group-003076-9c36fd77d95d`
Grouped report: `Docs/researches/groups/group-003076-9c36fd77d95d_research.md`

## `sources/bpf-next/drivers/platform/surface/aggregator/Kconfig`
- Purpose: Kconfig for the Surface System Aggregator Module subsystem itself.
- Important configuration: `SURFACE_AGGREGATOR` builds the SSAM/SSH core, `SURFACE_AGGREGATOR_BUS` enables the dedicated bus/client-device model, and `SURFACE_AGGREGATOR_ERROR_INJECTION` adds fault-injection support.
- Dependencies: requires `SERIAL_DEV_BUS` and `ACPI && !RISCV`; selects `CRC_ITU_T`, matching the SSH packet/message CRC usage visible elsewhere.
- Integration role: this is the feature gate for `core.c`, `controller.c`, packet/request layers, and optionally `bus.c`.
- Study notes: the help text clearly scopes support to SAM-over-SSH devices, not older SAM-over-HID generations.
