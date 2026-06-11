# Research: sources/bpf-next/arch/powerpc/platforms/83xx/mpc832x_rdb.c

Source group: `group-000841-60ba63614837`
Grouped report: `Docs/researches/groups/group-000841-60ba63614837_research.md`

## `sources/bpf-next/arch/powerpc/platforms/83xx/mpc832x_rdb.c`
Purpose: board support for MPC832x RDB with optional QE SPI/MMC board-device registration. Important symbols: QE SPI helper path `of_fsl_spi_probe()` / `fsl_spi_init()`, chip-select callback `mpc83xx_spi_cs_control()`, default `mmc_spi` board-info, `mpc832x_spi_init()`, and `mpc832x_rdb_setup_arch()` configuring `par_io` for QE UCCs. Dependencies include SPI core, MMC-over-SPI, QE/par_io, FSL clock frequency helpers, and common 83xx setup. Integration role: machine device initcall may synthesize platform SPI controllers and an MMC SPI device for legacy DTs; normal machine hooks do generic arch/PCI/IRQ init. Risks/study notes: this file mixes DT-driven discovery with legacy board-info registration, but explicitly skips the legacy path if a `mmc-spi-slot` node already exists.
