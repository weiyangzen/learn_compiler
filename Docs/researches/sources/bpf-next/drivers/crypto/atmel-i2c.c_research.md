# Research: sources/bpf-next/drivers/crypto/atmel-i2c.c

Source group: `group-001222-01f4ea1a0edb`
Grouped report: `Docs/researches/groups/group-001222-01f4ea1a0edb_research.md`

## `sources/bpf-next/drivers/crypto/atmel-i2c.c`
- Purpose: shared transport layer for Atmel/Microchip secure-element devices over I2C, including command framing, CRC generation, wake/sleep sequencing, synchronous send/receive, and asynchronous workqueue dispatch.
- Important symbols/configuration: `atmel_i2c_checksum()` implements the device CRC16 with bit-reversed output; exported command builders cover config read, OTP read, random, GenKey, and ECDH; `device_sanity_check()` rejects devices whose configuration/data zones are unlocked.
- Dependencies: I2C core, CRC16 helpers, workqueues, device properties/ACPI bus speed lookup, `atmel-i2c.h`.
- Integration role: reused by both the ECC KPP driver and the SHA204A HWRNG/OTP driver; it serializes device access with a per-client mutex and hides wake-token timing constraints.
- Risks: `atmel_i2c_send_receive()` sleeps and holds the client mutex across wake, command send, execution delay, response receive, and sleep; the workqueue is global, so device operations across clients share execution infrastructure; sanity check only reads lock bytes and does not validate response CRC explicitly in visible code.
- Study notes: the exported async API is simple: callers allocate `atmel_i2c_work_data`, fill or initialize `cmd`, then `atmel_i2c_enqueue()` and receive the final status via callback.
