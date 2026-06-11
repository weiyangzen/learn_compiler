# Research: sources/bpf-next/include/trace/events/i2c_slave.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/i2c_slave.h`
- Purpose: traces I2C slave-mode callback events and optional byte payloads.
- Important symbols: exported enums for `enum i2c_slave_event`, `show_event_type()`, and a single `i2c_slave` event recording adapter, address, callback return, event type, and at most one byte of data.
- Dependencies/integration: tied to slave callback flow on `struct i2c_client`; copies one byte only for `READ_REQUESTED`, `READ_PROCESSED`, and `WRITE_RECEIVED`.
- Risk/study note: payload length is intentionally fixed to 0 or 1 byte, so multi-byte slave protocols require correlation across repeated events.
