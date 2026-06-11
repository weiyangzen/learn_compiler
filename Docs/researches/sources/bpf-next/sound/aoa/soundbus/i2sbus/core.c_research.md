# Research: sources/bpf-next/sound/aoa/soundbus/i2sbus/core.c

Source group: `group-004206-2449397c041b`
Grouped report: `Docs/researches/groups/group-004206-2449397c041b_research.md`

## `sources/bpf-next/sound/aoa/soundbus/i2sbus/core.c`
- Purpose: macio/Open Firmware probe and teardown for Apple AOA I2S buses; allocates MMIO/IRQ/DMA resources, creates `struct i2sbus_dev`, registers it with the soundbus layer, and coordinates suspend/resume/shutdown.
- Important symbols/config: `force` module param bypasses missing `layout-id`; `i2sbus_match` matches OF node name `"i2s"`; `alloc_dbdma_descriptor_ring()`/`free_dbdma_descriptor_ring()` manage coherent DBDMA command memory; `i2sbus_get_and_fixup_rsrc()` contains device-tree layout special casing for layout IDs `76` and `36`.
- Dependencies/integration: depends on macio, OF address/IRQ helpers, Apple DBDMA, and the private control/PCM helpers declared in `i2sbus.h`; `i2sbus_add_dev()` wires `attach_codec`/`detach_codec`, requests three IRQs, maps three resources, enables the cell/clock through the control layer, then exposes the bus via `soundbus_add_one()`.
- Risks/study notes: resource ownership is subtle because `soundbus_add_one()` can transition object lifetime to device core and the error path branches on `kobj.state_initialized`; bus identification assumes node names like `i2s-a`; layout/device-id heuristics are explicitly workaround code for broken Apple DTs, so board support is intentionally narrow.
