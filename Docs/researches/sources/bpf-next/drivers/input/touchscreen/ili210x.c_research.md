# Research: sources/bpf-next/drivers/input/touchscreen/ili210x.c

Source group: `group-002034-274bede7e9f1`
Grouped report: `Docs/researches/groups/group-002034-274bede7e9f1_research.md`

## `sources/bpf-next/drivers/input/touchscreen/ili210x.c`
- Purpose: shared Ilitek ILI210x/211x/212x/251x I2C driver with per-chip touch parsers, IRQ or polling mode, optional calibrate sysfs, and a substantial ILI251x firmware-update implementation.
- Important symbols: `ili2xxx_chip` vtable selects read/parsing/polling behavior; `ili210x_process_events()` loops with software polling after IRQs for chips that need it; ILI251x code handles mode switching, ihex linearization, CRC checks, firmware writes, and sysfs-exposed metadata.
- Dependencies/integration: I2C plus optional reset GPIO; `request_ihex_firmware()` for `ilitek/ili251x.bin`; dynamic sysfs visibility based on chip capabilities; OF/I2C match tables select chip profiles.
- Risks/study notes: firmware update path is complex and intrusive, including bootloader/application mode switches and IRQ masking; `ili251x_read_reg_common()` returns `ret` rather than normalized `error` on failure, which is worth rereading; mixed IRQ/polling semantics are chip-specific.
