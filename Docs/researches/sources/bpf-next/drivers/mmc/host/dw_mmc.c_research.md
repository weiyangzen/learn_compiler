# Research: sources/bpf-next/drivers/mmc/host/dw_mmc.c

Source group: `group-002317-c76e4ace749c`
Grouped report: `Docs/researches/groups/group-002317-c76e4ace749c_research.md`

## `sources/bpf-next/drivers/mmc/host/dw_mmc.c`
- Purpose: main Synopsys DesignWare MMC/SD/SDIO host controller driver, implementing request state machine, IRQ handling, PIO and DMA data paths, runtime PM, debugfs, voltage switch flow, and common host initialization.
- Important symbols/config: request states (`STATE_*` used throughout), host ops `dw_mci_ops`, DMA backends (`dw_mci_idmac_ops`, `dw_mci_edmac_ops`), timers (`cmd11_timer`, `cto_timer`, `dto_timer`), request engine `dw_mci_start_request()`/`dw_mci_work_func()`, IRQ entry `dw_mci_interrupt()`, bus setup `dw_mci_setup_bus()`, and public lifecycle APIs `dw_mci_alloc_host()`, `dw_mci_probe()`, `dw_mci_remove()`, `dw_mci_runtime_suspend()/resume()`.
- Dependencies: MMC core, regulators, runtime PM, DMA mapping + DMAengine, scatter-gather iterators, clocks/resets, OF/property parsing, optional SoC hooks via `struct dw_mci_drv_data`.
- Integration role: foundational engine used by PCI, platform, and all SoC-specific `dw_mmc-*` wrappers in this group. SoC drivers mainly override timing, tuning, voltage, timeout, or init hooks.
- Risks: this is a complex concurrent state machine with IRQ + timers + workqueue + DMA callbacks. Notable fragile areas are command/data completion races, fallback between DMA and PIO, partial-buffer FIFO handling for unaligned transfers, and recovery after errors/timeouts/reset. The driver intentionally uses timer-based “paranoia” around missing IRQs, so debugging must include both hardware and software timeout paths.
- Study notes: best reading order is `dw_mci_probe()` for setup, `dw_mci_request()`/`dw_mci_start_request()` for submission, `dw_mci_interrupt()` for event capture, then `dw_mci_work_func()` for state transitions. The SoC extension surface is `struct dw_mci_drv_data`; most other files in this group only feed that interface.
