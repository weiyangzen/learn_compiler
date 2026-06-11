# Research: sources/bpf-next/drivers/staging/greybus/i2c.c

Source group: `group-003317-2b69b7349fe6`
Grouped report: `Docs/researches/groups/group-003317-2b69b7349fe6_research.md`

## `sources/bpf-next/drivers/staging/greybus/i2c.c`
- Purpose: I2C adapter bridge that exposes a Greybus I2C CPort as a Linux `i2c_adapter`.
- Important symbols: `struct gb_i2c_device`, cached functionality bits, `gb_i2c_operation_create()` for packing a multi-message transfer request, and `gb_i2c_transfer_operation()` for synchronous execution/response decoding.
- Configuration/protocol details: Greybus and Linux functionality/flag bitmaps currently map identically; all read payload bytes are packed contiguously in the response and unpacked into `I2C_M_RD` messages in order.
- Dependencies/integration: gbphy transport, Linux I2C core, Greybus I2C protocol ops, runtime PM via gbphy.
- Risks: assumes protocol and Linux flags remain bit-compatible; transfer size calculations use 32-bit accumulation and `u16` op count, so extremely large message arrays are explicitly rejected but aggregate data-size overflow is still a conceptual audit point; expected transfer errors `-EAGAIN` and `-ENODEV` are intentionally not logged.
- Study notes: `gb_i2c_operation_create()` is the essential wire-format encoder; read it when tracing Greybus I2C packet layout.
