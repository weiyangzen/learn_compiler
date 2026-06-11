# Research: sources/bpf-next/sound/soc/codecs/rt5514-spi.h

Source group: `group-004305-a672ba11c147`
Grouped report: `Docs/researches/groups/group-004305-a672ba11c147_research.md`

## `sources/bpf-next/sound/soc/codecs/rt5514-spi.h`
Header for RT5514 SPI transport helpers and DSP buffer constants.

Important symbols/configuration:
- `RT5514_SPI_BUF_LEN` fixes burst chunking at 240 bytes.
- Defines DSP SRAM/IRQ-mapped addresses: `RT5514_BUFFER_VOICE_BASE`, `...LIMIT`, `...WP`, `RT5514_IRQ_CTRL`.
- `RT5514_IRQ_STATUS_BIT` is the pending-data bit used by the SPI PCM shim.
- Exposes `rt5514_spi_burst_read()` and `rt5514_spi_burst_write()`.

Dependencies and integration:
- Used by both `rt5514-spi.c` and, conditionally, `rt5514.c`.
- When `CONFIG_SND_SOC_RT5514_SPI` is off, callers in `rt5514.c` are compiled out by preprocessor guards rather than stubbed here.

Risks:
- Comments say burst lengths “must be a multiple of 8”, but the prototypes cannot enforce it.
- Address constants are raw DSP-mapped addresses, not regmap logical offsets.

Study notes:
- This file is the key bridge between control-plane I2C code and data/firmware-plane SPI code for RT5514.
