# Research: sources/bpf-next/drivers/mmc/core/Makefile

Source group: `group-002313-51ef5b2dde32`
Grouped report: `Docs/researches/groups/group-002313-51ef5b2dde32_research.md`

## `sources/bpf-next/drivers/mmc/core/Makefile`
- Purpose: Kbuild composition for MMC core objects.
- Important symbols/configuration: `mmc_core-y` aggregates bus/host/card/SD/SDIO/core pieces; optional additions include `pwrseq.o`, `debugfs.o`, `crypto.o`, `mmc_block.o`, `mmc_test.o`, and `sdio_uart.o`.
- Dependencies: follows Kconfig symbols such as `CONFIG_OF`, `CONFIG_DEBUG_FS`, `CONFIG_MMC_BLOCK`, and `CONFIG_MMC_CRYPTO`.
- Integration role: shows the structural split between the core library object `mmc_core.o`, the block driver `mmc_block.o`, and optional helpers/modules.
- Risks/study notes: useful as a roadmap; `block.c`, `core.c`, `bus.c`, `host.c`, and `debugfs.c` are the central files for subset A.
