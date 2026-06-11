# Research: sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-eeprom.c

Source group: `group-002174-f626a3d9b827`
Grouped report: `Docs/researches/groups/group-002174-f626a3d9b827_research.md`

## `sources/bpf-next/drivers/media/pci/solo6x10/solo6x10-eeprom.c`
- Purpose: bit-banged EEPROM access layer for SOLO6x10 boards.
- Important symbols/configuration:
  - Defines control bits (`EE_SHIFT_CLK`, `EE_CS`, `EE_DATA_WRITE`, `EE_DATA_READ`, `EE_ENB`) and command opcodes (`EE_EWEN_CMD`, `EE_WRITE_CMD`, `EE_READ_CMD`, etc.).
  - `solo_eeprom_cmd()` clocks out the command+address prefix.
  - `solo_eeprom_ewen()` toggles write-enable state and reads back return bits.
  - `solo_eeprom_read()` and `solo_eeprom_write()` implement 16-bit word transactions using the device EEPROM control register.
- Dependencies:
  - Uses `solo_reg_read/write()` and small delays; invoked by sysfs handlers in `solo6x10-core.c`.
- Integration role:
  - Provides board EEPROM read/write services, including MAC/config data exposure through sysfs.
- Risks:
  - Busy-wait style and raw register sequencing are timing-sensitive.
  - `solo_eeprom_write()` returns `!retval`, so success is encoded as `0`; callers must treat it like a status code, not bytes written.
- Study notes:
  - The code is close to a reference serial EEPROM protocol implementation; read it with the sysfs EEPROM hooks in core to understand user exposure.
