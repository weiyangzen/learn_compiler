# Research: sources/bpf-next/drivers/iio/accel/mma9551_core.c

Source group: `group-001923-8d450b9bb34c`
Grouped report: `Docs/researches/groups/group-001923-8d450b9bb34c_research.md`

## `sources/bpf-next/drivers/iio/accel/mma9551_core.c`
Purpose: shared mailbox transport and firmware-application helper library for MMA955x intelligent sensor parts.

- Central primitive is `mma9551_transfer()`, which writes a mailbox command request and polls response mailboxes until `COCO` is set, then validates app ID, error code, and returned length.
- The file exports a broad API under namespace `IIO_MMA9551`:
  - config/status byte and word read/write helpers
  - bulk word read/write helpers
  - masked config updates
  - GPIO-to-application bit routing
  - version readout
  - device/runtime power state helpers
  - accelerometer channel/scaling helpers
  - application reset
- Important protocol details:
  - offsets are 12-bit.
  - data is mostly big-endian on the wire for word accesses.
  - callers must provide locking; comments explicitly document that no internal serialization is performed.
- Integration role: shared substrate for both `mma9551.c` and `mma9553.c`; these higher-level drivers never speak raw mailbox format directly.
- Risks:
  - `i2c_transfer()` positive short-transfer counts are not explicitly validated against expected message count.
  - helper APIs assume callers obey lock requirements; misuse would create cross-application mailbox races.
- Study note: understanding `mma9551_transfer()` and the application IDs from the header is prerequisite for either higher-level driver.
