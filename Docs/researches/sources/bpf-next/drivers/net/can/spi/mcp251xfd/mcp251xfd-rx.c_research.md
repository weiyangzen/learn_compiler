# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-rx.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-rx.c`
- Purpose: receives frames from controller RX FIFOs, converts hardware objects into Linux CAN/CAN-FD skbs, timestamps them, and advances FIFO tail pointers.
- Important symbols/config: FIFO state helpers, `mcp251xfd_get_rx_len()`, `mcp251xfd_hw_rx_obj_to_skb()`, `mcp251xfd_handle_rxif_ring()`, and public `mcp251xfd_handle_rxif()`.
- Dependencies/integration: uses `priv->map_rx` bulk reads, ring metadata from `mcp251xfd-ring.c`, timecounter-based timestamp conversion, and CAN RX offload queueing.
- Risks/study notes: includes erratum workaround using monotonically increasing timestamps to detect stale RX objects when FIFO head bits are corrupted; on `-EBADMSG` it only advances over known-good frames; RX IRQ coalescing forces ring 0 handling even without explicit RXIF bits.
