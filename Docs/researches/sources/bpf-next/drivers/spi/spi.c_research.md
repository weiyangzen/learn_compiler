# Research: sources/bpf-next/drivers/spi/spi.c

Source group: `group-003313-409b9dba6478`
Grouped report: `Docs/researches/groups/group-003313-409b9dba6478_research.md`

## `sources/bpf-next/drivers/spi/spi.c`
Purpose: Linux SPI core implementation. It defines the `spi` bus, SPI device/controller lifecycle, sysfs statistics, driver matching/probing, queued transfer execution, DMA mapping, DT/ACPI enumeration, message validation/optimization, and public sync/async APIs.

Important symbols/configuration:
- Bus and registration: `spi_bus_type`, `__spi_register_driver()`, `spi_register_controller()`, `spi_unregister_controller()`, `spi_alloc_device()`, `spi_add_device()`, `spi_new_device()`.
- Queueing/execution: `spi_transfer_one_message()`, `__spi_pump_messages()`, `spi_finalize_current_message()`, `spi_controller_initialize_queue()`.
- Validation/optimization: `__spi_validate()`, `spi_split_transfers_maxsize()`, `spi_split_transfers_maxwords()`, `spi_optimize_message()`.
- Enumeration: `of_register_spi_devices()`, `acpi_register_spi_devices()`, `spi_register_board_info()`.
- Statistics/sysfs: per-CPU `spi_statistics`, generated `statistics/*` attributes for controllers and devices.
- Timing/CS: `spi_set_cs()`, `spi_delay_to_ns()`, `spi_delay_exec()`, `spi_set_cs_timing()`.

Dependencies:
- Core kernel device model, sysfs, runtime PM, DMA API, GPIO descriptors, OF/ACPI/fwnode, kthread worker API, PTP timestamp helpers, tracepoints, percpu stats.
- SPI controller drivers plug in via callbacks like `setup`, `transfer_one`, `transfer_one_message`, `prepare_message`, `can_dma`, `optimize_message`.

Integration role:
- This is the central glue between SPI protocol drivers, SPI controller drivers, firmware enumeration, and userspace-visible device objects.
- `spidev.c` and all controller drivers rely on these exported interfaces and invariants.

Risks:
- Concurrency is subtle: queue state, `io_mutex`, `bus_lock_mutex`, `queue_lock`, completion ordering, and suspend interaction must align.
- CS handling has many branches (GPIO CS, active-high, multi-CS, CS timing, emulated `SPI_CS_WORD`), so controller-specific bugs can surface as wrong line toggling.
- DMA fallback path mutates message state (`dummy_tx/rx`, mapped SGs, fallback-to-PIO) and is easy to mis-handle in controller drivers.
- Firmware parsing rejects inconsistent lane maps / widths and multi-CS misuse; errors here block device creation.
- Message optimization alters transfer lists and depends on balanced unoptimize/release paths.

Study notes:
- Read this as subsystems: registration/enumeration, transfer engine, validation/optimization, then helpers.
- Tracepoints (`trace/events/spi.h`) and sysfs statistics are the main observability hooks.
- The immediate sync fast-path in `__spi_sync()` bypasses queueing only when `queue_empty` and `!must_async`.
