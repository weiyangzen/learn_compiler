# Research: sources/bpf-next/drivers/leds/leds-expresswire.c

Source group: `group-002065-d92b237cda85`
Grouped report: `Docs/researches/groups/group-002065-d92b237cda85_research.md`

## `sources/bpf-next/drivers/leds/leds-expresswire.c`
Purpose: shared helper library for Kinetic ExpressWire GPIO pulse protocols used by other LED drivers. Important symbols are `expresswire_enable()`, `expresswire_write_u8()`, and the internal bit-banging helpers (`start`, `end`, `set_bit`) that honor timing fields from `struct expresswire_common_props`. Dependencies are GPIO descriptors, busy-wait delays, and IRQ save/restore to preserve pulse timing. Integration role: exported symbol namespace `"EXPRESSWIRE"` for protocol reuse; main risks are timing fragility, CPU-local interrupt masking only, and dependence on non-sleeping GPIO operations in critical paths.
