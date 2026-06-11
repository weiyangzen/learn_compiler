# Research: sources/bpf-next/scripts/mod/devicetable-offsets.c

Source group: `group-004190-4a5c1eb63455`
Grouped report: `Docs/researches/groups/group-004190-4a5c1eb63455_research.md`

## `sources/bpf-next/scripts/mod/devicetable-offsets.c`
Compile-time extractor that emits `DEFINE()` constants for sizes and field offsets of `struct ..._device_id` types from `<linux/mod_devicetable.h>`. Its only purpose is to produce a host-consumable offset header for `file2alias.c`, avoiding direct layout assumptions across architectures; the maintenance risk is that any new device-id type/field used by alias generation must be added here in lockstep.
