# Research: sources/bpf-next/drivers/spi/spi-intel.c

Source group: `group-003304-40be8ad5162d`
Grouped report: `Docs/researches/groups/group-003304-40be8ad5162d_research.md`

## `sources/bpf-next/drivers/spi/spi-intel.c`
- Purpose: core Intel PCH/PCU SPI flash controller driver exposing SPI NOR flash chips through `spi-mem`, with both hardware and software sequencer support.
- Important symbols/config: `struct intel_spi` tracks register windows, lock/protection state, chip topology, sequencer mode, supported opcodes, and chosen mem-op table. Core helpers are `intel_spi_init()`, `intel_spi_read_desc()`, `intel_spi_fill_partition()`, and the operation executors (`intel_spi_read_reg()`, `write_reg()`, `read()`, `write()`, `erase()`) backed by `intel_spi_hw_cycle()` / `intel_spi_sw_cycle()`.
- Dependencies/integration: depends on SPI NOR opcodes, MTD partitioning, `spi-mem` dirmap support, transport wrappers (`pci`/`platform`), and x86 platform data describing the controller type and optional `set_writeable` hook.
- Risks: writable/protected/locked behavior is firmware-governed and partially user-overridable through module params; SW sequencer support is limited to BIOS-programmed opmenus when locked; operations are tightly bounded by 64-byte FIFO and 4 KiB HW-sequencer boundaries; descriptor parsing assumes Intel flash descriptor layout.
- Study notes: the central distinction is HW sequencer vs SW sequencer. The driver also synthesizes child `spi-nor` devices manually instead of waiting for external device enumeration.
