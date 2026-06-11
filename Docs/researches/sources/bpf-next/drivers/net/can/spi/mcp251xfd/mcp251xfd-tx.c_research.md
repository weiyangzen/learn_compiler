# Research: sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-tx.c

Source group: `group-002360-f4d03e996b33`
Grouped report: `Docs/researches/groups/group-002360-f4d03e996b33_research.md`

## `sources/bpf-next/drivers/net/can/spi/mcp251xfd/mcp251xfd-tx.c`
- Purpose: converts outgoing skbs into controller TX objects, schedules SPI transfer + request-to-send, and handles async fallback when immediate SPI submission is busy.
- Important symbols/config: `mcp251xfd_tx_obj_from_skb()` encodes CAN/CAN-FD ID/flags/DLC/data and optional CRC; `mcp251xfd_start_xmit()` manages queue flow and echo skb ownership; `mcp251xfd_tx_obj_write_sync()` is the workqueue retry path.
- Dependencies/integration: uses TX ring data from `mcp251xfd-ring.c`, CRC helpers, CAN echo APIs, and the TEF path for completion/timestamps.
- Risks/study notes: queue stop/wake is driven by ring fullness and workqueue busy state; error recovery drops the skb and rewinds `tx_ring->head`; payload sanitization pads unused bytes, which is important for deterministic CRC and controller RAM contents.
