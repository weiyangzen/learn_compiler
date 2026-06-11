# Research: sources/bpf-next/drivers/gpio/gpio-max7300.c

Source group: `group-001310-5583a275d0b7`
Grouped report: `Docs/researches/groups/group-001310-5583a275d0b7_research.md`

## `sources/bpf-next/drivers/gpio/gpio-max7300.c`
- Purpose: I2C transport wrapper for the generic MAX730x GPIO expander core.
- Important symbols/configuration: defines SMBus byte-data read/write helpers and passes them into a heap-allocated `struct max7301`; probe requires `I2C_FUNC_SMBUS_BYTE_DATA`.
- Dependencies/integration: I2C driver `max7300`; actual GPIO logic lives in `__max730x_probe()` / `__max730x_remove()` from `gpio-max730x.c`.
- Risks/study notes: functionality is thin by design; behavior differences from MAX7301 are transport-level only here.
