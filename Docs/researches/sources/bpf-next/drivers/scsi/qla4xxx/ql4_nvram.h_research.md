# Research: sources/bpf-next/drivers/scsi/qla4xxx/ql4_nvram.h

Source group: `group-003270-ab05843ac45f`
Grouped report: `Docs/researches/groups/group-003270-ab05843ac45f_research.md`

## `sources/bpf-next/drivers/scsi/qla4xxx/ql4_nvram.h`

- Purpose: EEPROM/flash command constants and packed persistent-layout structs for 4010/4022 family NVRAM images.
- Important symbols: FM93Cxx geometry/opcode macros, Auburn EEPROM line-state bits, `struct bios_params`, `struct eeprom_port_cfg`, `struct eeprom_function_cfg`, and the large `struct eeprom_data` union with `isp4010` and `isp4022` layouts.
- Dependencies/configuration: tightly coupled to raw EEPROM offsets and hardware generation. Many field comments are offset-based, and both union members are `__attribute__((packed))`.
- Integration role: allows init code to interpret stored board IDs, model strings, serial numbers, MACs, subsystem IDs, boot parameters, and external hardware config values pulled from EEPROM.
- Risks: layout is ABI-sensitive and assumes compiler packing exactly matches hardware storage; bitfields in `struct bios_params` and mixed-endian multi-byte fields can be fragile across architectures/toolchains if misused.
- Study notes: read this as an on-flash schema, not a normal in-memory config model. The comments with offsets (`x00`, `x1FE`, etc.) are the critical source of truth for how `rd_nvram_word()` data is supposed to be interpreted.
