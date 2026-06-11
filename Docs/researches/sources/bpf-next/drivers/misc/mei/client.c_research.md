# Research: sources/bpf-next/drivers/misc/mei/client.c

Source group: `group-002306-21150615134c`
Grouped report: `Docs/researches/groups/group-002306-21150615134c_research.md`

## `sources/bpf-next/drivers/misc/mei/client.c`
- Purpose: MEI internal client state machine: firmware-client reference tracking, host-client allocation/linking, connect/disconnect, queue management, flow control, read/write execution, vtag bookkeeping, notification support, and DMA mapping.
- Important symbols/config: refcounted `mei_me_client` lifecycle helpers; queue/callback helpers (`mei_cl_alloc_cb`, `mei_io_cb_free`, `mei_cl_flush_queues`); connection paths `mei_cl_connect/disconnect`; read/write paths `mei_cl_read_start`, `mei_cl_write`, `mei_cl_irq_write`; notification and DMA map/unmap operations.
- Dependencies: HBM protocol helpers, runtime PM, waitqueues, DMA coherent allocation, and internal MEI device state from `mei_dev.h`.
- Integration role: core execution engine under both character-device access and the MEI client bus; `bus.c` mostly wraps these routines for subdrivers.
- Risks: concurrency is intricate: queue ownership, `device_lock`, runtime PM, and wait/wakeup ordering all matter; timeout/error paths often force disconnect/reset behavior; fixed-address and vtag-capable clients follow different rules.
- Study notes: extended headers are attached only on first fragment; GSC commands can use DMA ring transport; `mei_cl_complete()` is the central completion demultiplexer by `fop_type`.
