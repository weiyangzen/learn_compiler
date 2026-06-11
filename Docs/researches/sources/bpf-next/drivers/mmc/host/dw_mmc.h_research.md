# Research: sources/bpf-next/drivers/mmc/host/dw_mmc.h

Source group: `group-002318-2827c0881e4e`
Grouped report: `Docs/researches/groups/group-002318-2827c0881e4e_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc.h`
- Purpose: shared register map, state definitions, host structures, DMA abstraction, and variant hooks for the Synopsys DesignWare MMC host driver family.
- Important symbols: `struct dw_mci` is the central runtime state with request/data pointers, event bits, timers, clocks, FIFO helpers, DMA mode selection, quirks, and locking rules documented inline; `struct dw_mci_dma_ops` abstracts internal/external DMA engines; `struct dw_mci_drv_data` carries SoC-specific hooks such as `init`, `set_ios`, tuning, voltage switching, timeout handling, and reset.
- Configuration surface: register offsets (`SDMMC_*`), bitfields (`SDMMC_CTRL_*`, `SDMMC_CMD_*`, `SDMMC_INT_*`, etc.), version IDs (`DW_MMC_240A`, `DW_MMC_280A`), transfer modes (`PIO`, `IDMAC`, `EDMAC`), and quirks like extended timeout or forced 32-bit FIFO access on 64-bit FIFOs.
- Dependencies: MMC core types, scatterlists, DMAengine, reset framework, timers/workqueues, and optional fault-injection support; inline FIFO accessors rely on raw MMIO semantics and careful endianness preservation.
- Integration role: this header defines the ABI between the core DesignWare implementation and per-platform glue drivers, especially around DMA callbacks and `drv_data` hooks.
- Risks/study notes: the inline locking/order comments are critical because ISR-to-bottom-half synchronization depends on event-bit ordering and barriers; also note the overloaded interrupt bit 10 (`HTO` vs `VOLT_SWITCH`) and the special 64-bit FIFO-on-32-bit-access workaround helpers.
