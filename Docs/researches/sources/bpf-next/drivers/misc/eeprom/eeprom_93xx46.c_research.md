# Research: sources/bpf-next/drivers/misc/eeprom/eeprom_93xx46.c

Source group: `group-002303-2c595d534865`
Grouped report: `Docs/researches/groups/group-002303-2c595d534865_research.md`

## `sources/bpf-next/drivers/misc/eeprom/eeprom_93xx46.c`
- Purpose: SPI `nvmem` provider for 93xx46-family Microwire EEPROMs, with optional sysfs erase support and per-chip quirks for instruction framing and read semantics.
- Important symbols: `struct eeprom_93xx46_platform_data`, `struct eeprom_93xx46_dev`, `EE_ADDR8/EE_ADDR16`, `EE_SIZE1K/2K/4K`, quirk bits `SINGLE_WORD_READ`, `INSTRUCTION_LENGTH`, `EXTRA_READ_CYCLE`; read/write entrypoints are `eeprom_93xx46_read()` and `eeprom_93xx46_write()`.
- Dependencies/config: SPI core, GPIO descriptor for optional `"select"` line, firmware properties `"data-size"` and `"read-only"`, OF/SPI ID tables, and `devm_nvmem_register()` for userspace/kernel consumers.
- Integration role: probe builds platform data from firmware, derives `size` and `addrlen`, then exports the EEPROM as an `nvmem` device; writable parts also expose a write-only `erase` sysfs attribute that sequences `EWEN`/`ERAL`/`EWDS`.
- Risks: `eeprom_93xx46_read()` sets `t[1].len = count` even when a single-word-read quirk reduces `nbytes`, so quirked parts may still be asked for sequential data; `bits` is incremented inside the loop for `EXTRA_READ_CYCLE` and never reset, so later iterations use an inflated `bits_per_word`; out-of-range reads truncate/return `0` rather than a hard error.
- Study notes: command words are built as opcode plus address in the upper bits of a `u16`; erase/write enable and erase-all commands depend on `addrlen` layout, so quirked parts mostly differ in framing rather than higher-level control flow.
