# Research: sources/bpf-next/drivers/misc/eeprom/eeprom_93cx6.c

Source group: `group-002302-83ac020a1d3f`
Grouped report: `Docs/researches/groups/group-002302-83ac020a1d3f_research.md`

## `sources/bpf-next/drivers/misc/eeprom/eeprom_93cx6.c`
- Purpose: Bit-banged helper library for Microwire EEPROMs 93c46/93c66, exposing read/write primitives to other drivers.
- Important symbols/config:
  - Core bus sequencing helpers: `eeprom_93cx6_startup`, `cleanup`, pulse helpers, `write_bits`, `read_bits`.
  - Exported APIs: `eeprom_93cx6_read`, `multiread`, `readb`, `multireadb`, `wren`, `write`.
  - Uses function pointers in `struct eeprom_93cx6` for register I/O and quirk handling (`has_quirk_extra_read_cycle`).
- Dependencies/integration:
  - Consumers provide the low-level signal wiring in `struct eeprom_93cx6`; this file is generic protocol logic.
- Risks:
  - Timing is implemented with `ndelay`/`usleep_range`; correctness depends on caller-provided register access semantics.
  - Write completion polling is timeout-based and logs via `printk` on failure.
- Study notes: This is reusable protocol code, not a standalone driver; read it together with a concrete consumer to see signal mapping.
