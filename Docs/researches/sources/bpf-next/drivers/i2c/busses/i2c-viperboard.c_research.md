# Research: sources/bpf-next/drivers/i2c/busses/i2c-viperboard.c

Source group: `group-001916-8c4eafeb0436`
Grouped report: `Docs/researches/groups/group-001916-8c4eafeb0436_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-viperboard.c`
- Purpose: USB-backed I2C controller driver for the Nano River Technologies Viperboard, layered on the board’s MFD parent.
- Important symbols/config: module param `i2c_bus_freq`, Viperboard-specific message structs from `linux/mfd/viperboard.h`, `vprbrd_algorithm`, and adapter quirks capping read/write length at 2048 bytes.
- Dependencies: parent `struct vprbrd` state from platform data/driver data, USB bulk/control messaging, mutex serialization via parent `vb->lock`, and I2C core.
- Integration role: `probe()` translates the frequency parameter to a device-specific constant, sends a control message to configure bus speed, fills adapter metadata, and registers the adapter as a child platform device.
- Risks: read/write message framing is highly protocol-specific and manually chunked; `probe()` checks the frequency enum with a condition that looks inverted (`<= ...10KHZ && >= ...6MHZ`), worth reviewing against enum ordering.
- Study notes: reads are two-step: address/length announcement then bulk receive(s); writes push payload first, then send address metadata, then poll status.
