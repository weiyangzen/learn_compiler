# Research: sources/bpf-next/drivers/media/pci/cx18/cx18-i2c.c

Source group: `group-002158-ea3e8b191a4b`
Grouped report: `Docs/researches/groups/group-002158-ea3e8b191a4b_research.md`

## `sources/bpf-next/drivers/media/pci/cx18/cx18-i2c.c`
- Purpose: implements the CX23418’s two bit-banged I2C buses, subordinate device registration, and I2C hardware block initialization/reset.
- Important content: static maps `hw_addrs[]`, `hw_bus[]`, and `hw_devicenames[]` connect driver hardware flags to default I2C addresses/buses/device names; low-level `cx18_setscl/setsda/getscl/getsda` callbacks back the `i2c-algo-bit` interface.
- Key flows: `init_cx18_i2c()` builds both `i2c_adapter`s, resets the hardware I2C block if needed, sets clocking/interrupt mode, pulses GPIO-based I2C resets, and registers adapters; `cx18_i2c_register()` probes tuners, fixed-address chips, or IR devices based on hardware bit index; `cx18_find_hw()` returns the first registered subdev with a matching `grp_id`.
- Dependencies/integration: relies on GPIO reset control, register IO/IRQ definitions, V4L2 I2C helpers, and board-specific tuner probe address tables.
- Risks/study notes: the address/bus arrays must stay in exact bit-order sync with `CX18_HW_*`; some hardware is intentionally skipped or special-cased; string building for adapter names appends into a fixed template buffer and assumes sufficient room.
