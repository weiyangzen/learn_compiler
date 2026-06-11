# Research: sources/bpf-next/drivers/spi/spi-aspeed-smc.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-aspeed-smc.c`
- Purpose: ASPEED FMC/SPI memory controller driver focused on `spi-mem` operations and direct AHB-window mapping of flashes, with per-SoC window layout, clock-divider selection, and read timing calibration.
- Important symbols: `struct aspeed_spi` is the controller-wide state; `struct aspeed_spi_chip` is per-CS state including AHB mapping window and cached control values; `struct aspeed_spi_data` is the SoC descriptor table carrying layout/calibration/window callbacks. Core paths are `aspeed_spi_exec_mem_op()`, `aspeed_spi_dirmap_create()`, `aspeed_spi_dirmap_read()`, `aspeed_spi_set_window()`, and `aspeed_spi_do_calibration()`.
- Configuration details: per-platform static descriptors (`ast2400_*`, `ast2500_*`, `ast2600_*`, `ast2700_*`) define max CS count, IO capabilities, segment encoding, clock divider rules, minimum mapping window, and calibration algorithm. The controller exposes both `spi-mem` ops and user-mode `transfer_one`.
- Dependencies/integration: depends on two memory resources (registers and AHB window), enabled clock, child-count-based chipselect enumeration, SPI-mem framework, and DT match data to choose the right `aspeed_spi_data`.
- Risks: window sizing/alignment logic is complex and hardware-specific; trimming windows can force `force_user_mode`, degrading direct-map behavior; calibration assumes readable non-uniform flash contents in the first 16 KiB; many code paths manipulate global/shared timing registers while reasoning per chip-select.
- Study notes: this is the most architecture-heavy file in the set. The real abstractions are: `spi-mem` execution path, AHB direct-map path, platform window encoder/decoder callbacks, and calibration routines that tune read timing by replaying known data.
