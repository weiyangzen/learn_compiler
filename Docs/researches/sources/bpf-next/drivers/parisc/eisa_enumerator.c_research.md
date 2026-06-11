# Research: sources/bpf-next/drivers/parisc/eisa_enumerator.c

Source group: `group-002942-83378366cc42`
Grouped report: `Docs/researches/groups/group-002942-83378366cc42_research.md`

## `sources/bpf-next/drivers/parisc/eisa_enumerator.c`
- Purpose: parser for PA-RISC EISA EEPROM configuration data, used to enable boards, reserve resources, configure IRQ polarity, and perform port initialization.
- Important symbols/config: helpers `get_8/16/24/32()` decode little-endian EEPROM data; `parse_slot_config()` walks function records and dispatches to `configure_memory`, `configure_irq`, `configure_dma`, `configure_port`, `configure_port_init`; `init_slot()` validates read-ID and enables boards; `eisa_enumerator()` copies EEPROM into a buffer and iterates slots.
- Dependencies: EISA EEPROM layout macros from `asm/eisa_eeprom.h`, EISA port access, generic resource registration, IRQ polarity helpers from `eisa.c`.
- Integration role: converts firmware/config EEPROM records into concrete Linux resource reservations and early device-side port programming before higher-level EISA registration.
- Risks: parser is incomplete by its own comments (`FREEFORM`, some decode modes, CRC work TODO); resource allocations use dynamic `struct resource` per entry without visible cleanup; malformed length fields can fail enumeration.
- Study notes: this is a data-driven parser, not a driver proper. The slot/function record formats and flag bits are the main study surface.
