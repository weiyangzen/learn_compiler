# Research: sources/bpf-next/drivers/staging/greybus/raw.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/raw.c`
- Purpose: raw byte-stream/message Greybus driver exposing a character device per bundle for userspace send/receive of Greybus raw protocol packets.
- Important symbols: `struct gb_raw` holds connection, pending received-message list, disconnect synchronization, cdev, and embedded device; `struct raw_data` stores one queued received message; `receive_data()` enqueues inbound packets; `raw_read()` / `raw_write()` implement one-message-per-read/write semantics.
- Configuration/protocol details: messages are capped at `MAX_PACKET_SIZE`, queued receive data is capped at `MAX_DATA_SIZE`, and minors are allocated from `0..255`; probe registers both cdev and device via `cdev_device_add()`.
- Dependencies/integration: Greybus raw protocol, Linux character-device core, `ida`, list/mutex/rwsem primitives.
- Risks: reads are non-blocking in the sense that empty queue returns `0` immediately rather than waiting; receive overflow causes packet drops with logging but no backpressure; disconnect safety relies on `disconnect_lock` for writes only, while queued read-side data remains accessible until cleanup.
- Study notes: the driver is message-oriented, not stream-oriented. Its semantics are easiest to understand if you treat each write as one Greybus SEND op and each read as dequeueing exactly one unsolicited packet.
