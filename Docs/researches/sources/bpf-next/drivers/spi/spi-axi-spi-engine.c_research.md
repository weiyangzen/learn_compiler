# Research: sources/bpf-next/drivers/spi/spi-axi-spi-engine.c

Source group: `group-003300-3f6fddfd1cdf`
Grouped report: `Docs/researches/groups/group-003300-3f6fddfd1cdf_research.md`

## `sources/bpf-next/drivers/spi/spi-axi-spi-engine.c`
- Purpose: driver for Analog Devices AXI SPI Engine, where SPI messages are compiled into a micro-instruction stream written to command/data FIFOs; also supports SPI offload/triggered execution and optional stream DMA integration.
- Important symbols: `struct spi_engine_program` is the compiled instruction buffer; `struct spi_engine_message_state` tracks not-yet-written commands/TX data and not-yet-read RX data; `spi_engine_compile_message()` generates instruction programs; `spi_engine_transfer_one_message()` streams program/data into hardware and waits for `SYNC`; `spi_engine_offload_*` methods manage prepared offload programs.
- Configuration details: command encoding macros (`SPI_ENGINE_CMD_*`) model the controller microcode ISA; max speed is `ref_clk / 2`; offload memory sizes are discovered from registers on newer IP versions, otherwise defaulted; setup optionally supports CS inversion and MOSI idle level based on IP version.
- Dependencies/integration: depends on MMIO, two clocks (`s_axi_aclk`, `spi_clk`), IRQ, ADI AXI version registers, SPI core message optimization hooks (`optimize_message`, `unoptimize_message`), and SPI offload provider APIs.
- Risks: correctness depends on compiler-like preprocessing of messages; unsupported cases are rejected early (e.g. conflicting multi-lane modes for some optimizations, unsupported offload read-to-buffer usage); transfer completion hinges on `SYNC` events and a 5s wait timeout; offload semantics vary by IP version (`offload_requires_sync`).
- Study notes: this file is fundamentally different from register-per-transfer drivers. The central abstraction is “compile SPI message into a tiny program,” then feed command/TX FIFOs while draining RX FIFO under interrupt control.
