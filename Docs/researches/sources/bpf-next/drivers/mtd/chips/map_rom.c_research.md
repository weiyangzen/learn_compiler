# Research: sources/bpf-next/drivers/mtd/chips/map_rom.c

Source group: `group-002330-dc9b4690bae6`
Grouped report: `Docs/researches/groups/group-002330-dc9b4690bae6_research.md`

## `sources/bpf-next/drivers/mtd/chips/map_rom.c`
- Purpose: simple read-only map-backed ROM MTD driver.
- Important symbols: `map_rom_probe()`, `maprom_read()`, `maprom_write()`, `maprom_erase()`, `maprom_point()`, and `default_erasesize()`.
- Dependencies: device tree property lookup (`erase-size`), direct mapping fields in `map_info`, and generic chip-driver registration.
- Integration role: registered as `"map_rom"` and exposes an `MTD_ROM` device with direct point/unpoint support.
- Risks and study notes: write and erase both hard-fail with `-EROFS`; the only configurable geometry is `erasesize`, optionally pulled from DT without local validation.
