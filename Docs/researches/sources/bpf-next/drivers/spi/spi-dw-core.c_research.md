# Research: sources/bpf-next/drivers/spi/spi-dw-core.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-dw-core.c`
- Purpose: generic Synopsys DesignWare SPI controller core used by platform-specific glue drivers, covering host/target mode, IRQ/poll/DMA transfers, debugfs, and optional SPI-mem support.
- Important symbols/configuration: `dw_spi_set_cs()` handles native CS semantics; `dw_writer()`/`dw_reader()` move FIFO data; `dw_spi_transfer_one()` selects DMA vs IRQ vs polling; `dw_spi_update_config()` programs `CTRLR0/1`, clock divider, and RX sample delay; `dw_spi_exec_mem_op()` provides a special native-CS-safe SPI-mem implementation; `dw_spi_add_controller()`/`remove_controller()` are the public lifecycle APIs.
- Dependencies: internal helpers from `internals.h` and `spi-dw.h`, optional DMA ops supplied by glue, SPI/SPI-mem core, OF/property APIs, debugfs.
- Integration role: reusable controller core. Glue drivers populate `struct dw_spi` fields such as register base, IRQ, max clock, DMA ops, caps, and optional custom mem/set_cs behavior, then call `dw_spi_add_controller()`.
- Risks: SPI-mem path disables local IRQs/preemption to keep native CS asserted and avoid RX overflow, which is effective but sensitive to platform latency and max bus frequency; several behaviors depend on IP generation/cap bits; mixed DMA/PIO state uses shared fields and careful reset is required on errors.
- Study notes: the file’s main abstractions are hardware capability detection (`dw_spi_hw_init()`), generic transfer machinery, and the special-case memory-op path. For research, trace `dw_spi_add_controller()` first, then `dw_spi_transfer_one()`, then the SPI-mem helpers.
