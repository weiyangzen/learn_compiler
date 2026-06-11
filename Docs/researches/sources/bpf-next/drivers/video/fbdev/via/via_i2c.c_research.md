# Research: sources/bpf-next/drivers/video/fbdev/via/via_i2c.c

Source group: `group-003505-6061459c5178`
Grouped report: `Docs/researches/groups/group-003505-6061459c5178_research.md`

## `sources/bpf-next/drivers/video/fbdev/via/via_i2c.c`
Purpose: bit-banged I2C implementation over VIA display GPIO/I2C-style ports, exported both as Linux `i2c_adapter`s and direct byte helpers. Important symbols: low-level line control `via_i2c_setscl/getscl/setsda/getsda`, byte/block access helpers `viafb_i2c_readbyte/writebyte/readbytes`, adapter lookup `viafb_find_i2c_adapter()`, bus creation in `create_i2c_bus()`, and platform probe/remove. Dependencies/integration: core creates the `"viafb-i2c"` platform device; LCD/LVDS code and aux probing depend on these buses. Risks/study notes: helpers divide `target_addr` by 2 before giving it to Linux I2C, so callers use 8-bit shifted addresses; this convention must stay consistent across all transmitter code.
