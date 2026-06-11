# Research: sources/bpf-next/drivers/staging/fbtft/fbtft.h

Source group: `group-003316-e070d19f23f8`
Grouped report: `Docs/researches/groups/group-003316-e070d19f23f8_research.md`

## `sources/bpf-next/drivers/staging/fbtft/fbtft.h`
- Purpose: public interface for the FBTFT core, including data structures, exported helper prototypes, debug flags, and driver-registration macros.
- Important symbols: `struct fbtft_ops`, `struct fbtft_display`, `struct fbtft_platform_data`, `struct fbtft_par`, `write_reg()`, `FBTFT_REGISTER_DRIVER`, `FBTFT_REGISTER_SPI_DRIVER`.
- Dependencies/integration: all FBTFT drivers consume this header; macro-generated probe/remove glue ultimately routes into `fbtft_probe_common()`/`fbtft_remove_common()`.
- Risks: `fbtft_par` is the central mutable state object and mixes bus, fbdev, gamma, GPIO, and debug concerns; any extension must preserve those contracts. Driver-registration macros create fixed symbol names like `dt_ids`/`fbtft_driver_spi_driver`, so they are intended for one-use-per-translation-unit patterns.
- Study notes: debug flags are split between fbops and fbtftops; the shorthand levels are convenience masks, not separate logging subsystems.
