# Research: sources/bpf-next/drivers/spi/spi-davinci.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-davinci.c`
- Purpose: TI DaVinci/DA8xx/Keystone SPI master driver built on `spi_bitbang`, supporting polled, interrupt, and DMA transfer modes with per-device configuration.
- Important symbols/configuration: `struct davinci_spi_platform_data` describes IP variant/prescaler/quirks; `struct davinci_spi_config` is per-slave timing/parity/IO-mode config; `davinci_spi_setup_transfer()` programs `SPIFMT0` and optionally `SPIDELAY`; `davinci_spi_bufs()` is the central transfer routine switching between PIO/IRQ/DMA; OF parsing fills only a subset of pdata.
- Dependencies: platform resources, clock, DMAengine, GPIO descriptors, `spi_bitbang`, OF match data, optional board `controller_data`.
- Integration role: older-style SPI master with rich per-chip timing controls and optional DMA, exporting generic SPI message semantics rather than SPI-mem ops.
- Risks: uses only `SPIFMT0` regardless of chip select, so per-CS config is serialized in software; DMA RX-only workaround mutates `tx_sg`; timeout/error handling depends on flag polling; some DT comments admit incomplete binding coverage.
- Study notes: key branch is `davinci_spi_can_dma()` plus `spicfg->io_type`. This file mixes legacy board-data assumptions with partial DT support.
