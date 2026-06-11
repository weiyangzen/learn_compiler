# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ring.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-ring.c`
- Purpose: allocates logical RX/TEF/TX rings, maps them into controller RAM/FIFOs, and prebuilds SPI messages for common FIFO register operations.
- Important symbols/config: `mcp251xfd_cmd_prepare_write_reg()` builds register-write frames with optional CRC; `mcp251xfd_ring_init_tef/rx/tx()` populate ring metadata and precomputed transfers; `mcp251xfd_ring_alloc()` chooses object sizes/counts per CAN/CAN-FD mode; exported `mcp251xfd_ram_config`.
- Dependencies/integration: driven by ethtool/RAM layout settings, used during device open/start; timers `rx_irq_timer`/`tx_irq_timer` re-enable interrupts when coalescing is active.
- Risks/study notes: correctness depends on ring object counts being powers of two; code assumes TEF size matches TX object count; several SPI transfer arrays rely on the last transfer having `cs_change=0` to avoid leaving chip-select asserted.
