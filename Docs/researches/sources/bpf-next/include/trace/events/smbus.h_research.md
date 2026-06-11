# Research: sources/bpf-next/include/trace/events/smbus.h

Source group: `group-003859-89e195dde62e`
Grouped report: `Docs/researches/groups/group-003859-89e195dde62e_research.md`

## `sources/bpf-next/include/trace/events/smbus.h`
- Purpose: instruments SMBus transfer requests, replies, and final status in the I2C core SMBus path.
- Important symbols/configuration: three `TRACE_EVENT_CONDITION` events split write requests, read requests, and read/proc-call replies based on `read_write`, protocol, and result; payload capture logic switches on `I2C_SMBUS_*` protocol to decide how many bytes to copy from `union i2c_smbus_data`.
- Dependencies/integration/risk/study notes: depends on `linux/i2c.h` constants and the SMBus core calling conventions; integrates close to `i2c_smbus_xfer()`. The protocol-specific length logic is the main ABI detail to study, especially block-length handling via `data->block[0] + 1`.
