# Research: sources/bpf-next/drivers/spi/spi-cadence-quadspi.c

Source group: `group-003302-7ec63dcc1048`
Grouped report: `Docs/researches/groups/group-003302-7ec63dcc1048_research.md`

## `sources/bpf-next/drivers/spi/spi-cadence-quadspi.c`
- Purpose: SPI-mem-capable Cadence QSPI/OSPI host driver for NOR/NAND flashes, covering STIG command mode, direct AHB/DAC reads/writes, indirect transfers, optional DMA, runtime PM, and SoC-specific quirks.
- Important symbols/configuration: `struct cqspi_st` is the central controller state; `struct cqspi_driver_platdata` carries per-compatible capabilities/quirks/callbacks; `cqspi_exec_mem_op()` is the SPI-mem entrypoint; `cqspi_mem_process()` dispatches to STIG vs direct vs indirect paths; many `CQSPI_*` quirk bits gate behavior like disabling DAC/STIG/runtime PM or enabling external DMA/device reset.
- Dependencies: Linux SPI-mem core, platform/OF, bulk clocks, reset, runtime PM, DMAengine, completion/IRQ APIs, and Xilinx ZynqMP firmware mux APIs for Versal DMA mode. Device-tree properties drive timing/FIFO/trigger-address/CS topology.
- Integration role: registers as a `platform_driver`, exposes `spi_controller_mem_ops`, builds per-flash timing data from child nodes, and maps SoC compatibles in `cqspi_dt_ids` to quirk tables and DMA helpers.
- Risks: heavy complexity around DTR/octal setup, interrupt-vs-polling races in indirect read, DMA mode toggling/reset ordering, refcount-based teardown, and many SoC-specific branches; direct-mode memory copies assume address range fits AHB window; write-completion behavior changes based on flash/controller limitations.
- Study notes: follow flow `probe -> controller_init -> spi_register_controller -> exec_mem_op`; key transfer helpers are `cqspi_command_read/write()`, `cqspi_read()/write()`, `cqspi_indirect_*_execute()`, and `cqspi_versal_indirect_read_dma()`; compatible tables at bottom are the quickest way to understand feature deltas.
