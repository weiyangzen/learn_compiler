# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-tef.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-tef.c`
- Purpose: handles the Transmit Event FIFO, completing echo skbs, publishing TX timestamps, freeing queue space, and detecting stale TEF entries.
- Important symbols/config: `mcp251xfd_get_tef_len()`, `mcp251xfd_tef_obj_read()`, `mcp251xfd_handle_tefif_one()`, and public `mcp251xfd_handle_tefif()`.
- Dependencies/integration: tied to TX ring bookkeeping in `mcp251xfd-tx.c` and shared `can_rx_offload_get_echo_skb_queue_timestamp()` completion path; uses TEF `uinc_xfer` prepared by ring init.
- Risks/study notes: erratum workaround validates TEF sequence numbers against expected tail; TEF completion also clears remembered ECC state, so TX/ECC recovery behavior depends on successful TEF progress.
