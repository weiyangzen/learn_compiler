# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-core.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-core.c`
- Purpose: main probe/open/stop/IRQ/runtime-PM logic for Microchip MCP2517FD/MCP2518FD/MCP251863 SPI CAN-FD controllers; wires Linux CAN netdev lifecycle to chip mode, clock, ECC, GPIO, timestamp, FIFO, and interrupt handling.
- Important symbols/config: per-model `mcp251xfd_devtype_data_*` quirk tables; CAN timing constants `mcp251xfd_bittiming_const`, `mcp251xfd_data_bittiming_const`, `mcp251xfd_tdc_const`; chip mode helpers `mcp251xfd_chip_*`; IRQ dispatch in `mcp251xfd_irq`; probe/autodetect in `mcp251xfd_probe()` and `mcp251xfd_register_chip_detect()`.
- Dependencies/integration: uses regmap accessors from `mcp251xfd-regmap.c`, ring/FIFO/timestamp helpers from sibling files, Linux CAN core (`open_candev`, `can_bus_off`, `can_rx_offload_*`), SPI/clk/regulator/runtime PM/GPIO subsystems, and OF/SPI device tables for binding.
- Risks/study notes: this file encodes many silicon errata workarounds and mode-transition retries; error paths aggressively dump state and disable interrupts; RX_INT and XSTBYEN repurpose GPIO pins and can conflict with gpiochip use; runtime suspend/resume performs soft reset + clock re-init, so state reconstruction depends on higher-level start paths.
