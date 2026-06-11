# Research: sources/bpf-next/drivers/staging/greybus/spilib.h

Source group: `group-003318-d5c8a114359b`
Grouped report: `Docs/researches/groups/group-003318-d5c8a114359b_research.md`

## `sources/bpf-next/drivers/staging/greybus/spilib.h`
- Purpose: minimal public interface for the Greybus SPI helper library.
- Key symbols: `struct spilib_ops` with optional hardware prepare/unprepare callbacks; `gb_spilib_master_init()` / `gb_spilib_master_exit()`.
- Dependencies/integration: intended for Greybus SPI PHY drivers like `spi.c`; only forward-declares `struct device` and `struct gb_connection`.
- Risks/study notes: narrow ABI surface; callers must supply a valid Greybus connection and any optional lifecycle hooks.
