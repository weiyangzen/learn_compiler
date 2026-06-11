# Research: sources/bpf-next/include/linux/eeprom_93cx6.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/eeprom_93cx6.h`
Driver-facing helper header for 93cx6 serial EEPROM access. It defines opcode/address-width constants, the controller callback struct `struct eeprom_93cx6`, read/write/multiread entry points, write-enable control, and a quirk helper for extra read cycles. Dependencies are minimal plus `BIT()` and endian types; integration role is a generic bit-banged EEPROM abstraction reused by network and other drivers. Risks/study notes: register access is callback-driven and side-effectful via mutable `reg_*` fields, supported widths differ by chip, and the quirk flag changes wire-level timing/protocol.
