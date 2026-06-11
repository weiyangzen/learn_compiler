# Research: sources/binutils-gdb/sim/ppc/hw_eeprom.c

Source group: `group-000638-cc2c80eeabe3`
Grouped report: `Docs/researches/groups/group-000638-cc2c80eeabe3_research.md`

## `sources/binutils-gdb/sim/ppc/hw_eeprom.c`
- Purpose/integration: byte-addressable EEPROM/flash model with command-sequence state machine, time-based programming/erase emulation, persistence hooks, and direct instance access.
- Important symbols/risks/study notes: `hw_eeprom_states`, `read_byte`, `write_byte`, `start_programming_byte`, `start_erasing_chip`, `start_erasing_sector`, and `dump_eeprom` define the protocol; required properties include sector geometry, delays, and JEDEC-like codes. Risks: timing is polled via event-queue timestamps rather than scheduled callbacks, output-file assignment appears buggy (`output-file` stores into `input_file_name`), and many invalid sequences merely trace/reset instead of enforcing stricter hardware behavior.
