# Research: sources/bpf-next/drivers/spi/spi-mux.c

Source group: `group-003306-d7e451aa03ed`
Grouped report: `Docs/researches/groups/group-003306-d7e451aa03ed_research.md`

## `sources/bpf-next/drivers/spi/spi-mux.c`

- Purpose: Virtual SPI controller that uses a Linux mux consumer to fan one parent SPI device out into multiple downstream “chip selects.”
- Important symbols/configuration: `struct spi_mux_priv` keeps the upstream `spi_device`, current mux state, and the child message callback/context that gets temporarily replaced; `SPI_MUX_NO_CS` marks uninitialized selection.
- Dependencies: SPI core async messaging, mux consumer API, parent SPI device/controller behavior.
- Integration role: `spi_mux_probe()` creates a new `spi_controller` whose `transfer_one_message()` selects the mux state, copies child bus settings onto the parent SPI device, swaps the message callback to `spi_mux_complete_cb()`, and submits the message upstream with `spi_async()`.
- Risks: callback/context/device rewriting is delicate and is why `must_async` plus `defer_optimize_message` are set; configuration changes only happen on CS changes, so stale parent settings would matter if that caching were wrong; this layer assumes mux select/deselect is enough to serialize downstream access.
- Study notes: there is no real SPI engine here; the file is an adapter that makes a mux look like extra chip selects to the SPI core.
