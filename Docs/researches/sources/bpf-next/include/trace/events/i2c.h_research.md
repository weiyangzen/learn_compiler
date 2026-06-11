# Research: sources/bpf-next/include/trace/events/i2c.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/i2c.h`
- Purpose: traces I2C transfers at the message level: writes, read requests, read replies, and final transfer result.
- Important symbols: four `TRACE_EVENT_FN` definitions (`i2c_write`, `i2c_read`, `i2c_reply`, `i2c_result`) plus explicit registration hooks `i2c_transfer_trace_reg/unreg`, so tracing can be enabled lazily.
- Dependencies/integration: depends on `struct i2c_adapter` / `i2c_msg` and copies message buffers into dynamic arrays for write/reply events. Risk/study note: read requests do not include data, only metadata; registration callbacks imply some runtime coupling beyond pure static tracepoint declaration.
