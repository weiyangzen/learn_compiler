# Research: sources/bpf-next/sound/soc/codecs/adau1977-spi.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1977-spi.c`
Purpose: SPI bus glue for ADAU1977/1978/1979.

Important symbols/configuration: `adau1977_spi_switch_mode()` uses the same three dummy reads to enter SPI mode; probe sets `16-bit` register addresses, `8-bit` values, and `read_flag_mask = 0x1`; OF matching is present.

Dependencies/integration: hands off to `adau1977_probe()` with type from SPI ID table.

Risks: same aliasing of `"adau1979"` to `ADAU1978` in ID table. SPI mode-switch is critical hardware sequencing.

Study notes: this wrapper is almost structurally identical to `adau1781-spi.c`.
