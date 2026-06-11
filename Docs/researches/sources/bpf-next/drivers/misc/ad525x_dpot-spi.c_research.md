# Research: sources/bpf-next/drivers/misc/ad525x_dpot-spi.c

Source group: `group-002299-bba1fd6a6af9`
Grouped report: `Docs/researches/groups/group-002299-bba1fd6a6af9_research.md`

## `sources/bpf-next/drivers/misc/ad525x_dpot-spi.c`
- Purpose: SPI transport shim for the same generic ADI digital potentiometer core.
- Important symbols: `write8()/write16()/write24()` and `read8()/read16()/read24()` implement protocol framing on top of `spi_write()`/`spi_read()`; `bops` binds those routines to the shared bus-ops interface; `ad_dpot_spi_probe()` forwards `spi_get_device_id(spi)->driver_data` and `name` into `ad_dpot_probe()`; `ad_dpot_spi_id[]` lists supported SPI parts.
- Dependencies/configuration: depends on SPI core and `ad525x_dpot.h`, and is built under `CONFIG_AD525X_DPOT_SPI`. Like the I2C file, only classic ID-table matching is visible here.
- Integration role: transport-only layer beneath the common digital-potentiometer core; it lets the same generic code serve a different wire protocol.
- Risks: `read16()` and `read24()` ignore the return value of the preceding `write16()/write24()` command phase, so a failed register-select write can be masked by a later read result. The implementation splits command and read into separate SPI calls rather than a single transfer sequence, which may be problematic for parts that require chip-select continuity across command/data phases.
- Study notes: the SPI path encodes “register + payload” widths explicitly in helper naming (`8/16/24`), which makes it easy to map chip command sizes but also pushes protocol assumptions into small wrappers rather than the generic core.
