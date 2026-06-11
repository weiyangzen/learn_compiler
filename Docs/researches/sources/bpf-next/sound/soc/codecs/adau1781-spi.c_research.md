# Research: sources/bpf-next/sound/soc/codecs/adau1781-spi.c

Source group: `group-004270-61681f53b309`
Grouped report: `Docs/researches/groups/group-004270-61681f53b309_research.md`

## `sources/bpf-next/sound/soc/codecs/adau1781-spi.c`
Purpose: SPI transport wrapper for ADAU1381/ADAU1781, including SPI mode-switching.

Important symbols/configuration: `adau1781_spi_switch_mode()` issues three dummy `spi_w8r8()` reads to force the part into SPI mode. Probe sets `24-bit` register addressing, `8-bit` values, and `read_flag_mask = 0x1`, then calls `adau1781_probe()` with chip type from `spi_device_id`.

Dependencies/integration: pairs with `adau1781.c`; remove path delegates to `adau17x1_remove()`. OF and SPI ID tables both supported.

Risks: `spi_get_device_id()` must succeed; otherwise probe fails with `-EINVAL`. The three-read mode-switch sequence is hardware-specific and critical.

Study notes: compare with `adau1977-spi.c`; both use the same CLATCH/dummy-read transition pattern.
