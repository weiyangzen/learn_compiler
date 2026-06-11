# Research: sources/bpf-next/sound/soc/codecs/rt5575-spi.c

Source group: `group-004305-a672ba11c147`
Grouped report: `Docs/researches/groups/group-004305-a672ba11c147_research.md`

## `sources/bpf-next/sound/soc/codecs/rt5575-spi.c`
SPI firmware-loader helper for ALC5575/RT5575. Unlike RT5514 SPI support, this file does not expose a PCM interface; it only creates/fetches an SPI device from DT and writes firmware blobs into DSP memory.

Important symbols/configuration:
- `rt5575_spi_get_device()` resolves a `spi-parent` phandle plus optional chip-select index, finds the controller, and instantiates a child `spi_device` dynamically with modalias `rt5575`.
- `rt5575_spi_burst_write()` formats burst writes using a packed buffer struct with little-endian address and fixed 240-byte payload space.
- `rt5575_spi_fw_load()` loads four firmware files and writes them to fixed DSP addresses `0x5f400000`, `0x5f600000`, `0x5f7fe000`, `0x5f7ff000`.

Dependencies and integration:
- Used by `rt5575.c` when the chip reports SPI-boot mode.
- Depends on firmware loader, OF phandles, SPI core, and definitions from `rt5575-spi.h`.

Risks:
- `rt5575_spi_burst_write()` always sends `sizeof(buf)` regardless of `end`, so each transaction includes stale/padded bytes beyond the live payload.
- `spi_new_device()` creates a device but this file never frees it; lifetime is delegated elsewhere and not shown here.
- No readback/verification of written firmware is performed.

Study notes:
- The driver assumes firmware segmentation and target addresses are fixed by hardware/ROM boot expectations.
- This is a transport helper, not a standalone Linux driver module.
