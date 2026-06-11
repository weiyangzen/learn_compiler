# Research: sources/bpf-next/drivers/spi/spi-bitbang.c

Source group: `group-003301-eca559b1f21e`
Grouped report: `Docs/researches/groups/group-003301-eca559b1f21e_research.md`

## `sources/bpf-next/drivers/spi/spi-bitbang.c`
- Purpose: shared SPI bitbang framework that turns per-word or per-transfer software I/O primitives into a registered `spi_controller`.
- Key symbols: `struct spi_bitbang_cs` stores per-device timing and function pointers. `spi_bitbang_setup_transfer()` derives half-period nanoseconds and selects 8/16/32-bit buffer walkers. `spi_bitbang_init()` wires controller callbacks. `spi_bitbang_start()` registers the controller and `spi_bitbang_stop()` unregisters it.
- Data path: if a driver does not provide `txrx_bufs`, the framework uses `spi_bitbang_bufs()` plus the default word walkers `bitbang_txrx_8/16/32`. `spi_bitbang_transfer_one()` optionally runs `setup_transfer()`, invokes the buffer routine, converts partial positive counts into `-EREMOTEIO`, and finalizes the transfer.
- Dependencies/integration: SPI core, `spi_bitbang` structures from `linux/spi/spi_bitbang.h`, optional GPIO-descriptor CS handling, and driver-provided `chipselect`, `txrx_word[]`, `set_line_direction`, or `set_mosi_idle`.
- Risks: the `busy` flag is only tracked under a mutex and is not itself a scheduler or queueing mechanism. Very low target clocks can overflow the delay bound and cause `-EINVAL`. Custom CS handling is subtle because the framework must coexist with SPI core GPIO-CS behavior.
- Study notes: this file is the canonical bridge between tiny software SPI engines and the full Linux SPI controller API. It is especially useful for understanding how default controller methods are synthesized from smaller primitives.
