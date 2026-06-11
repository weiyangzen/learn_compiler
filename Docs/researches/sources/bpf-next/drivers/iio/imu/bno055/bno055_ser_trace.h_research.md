# Research: sources/bpf-next/drivers/iio/imu/bno055/bno055_ser_trace.h

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bno055/bno055_ser_trace.h`
- Purpose: tracepoint definitions for serial transport observability.
- Important symbols: `send_chunk`, `cmd_retry`, `write_reg`, `read_reg`, and `recv` events capture raw byte streams and retry behavior. `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE bno055_ser_trace` are set for local header generation.
- Dependencies/integration: used only by `bno055_ser_core.c` and built conditionally under `CONFIG_TRACING`.
- Risks/study notes: tracepoints include raw register/data bytes, which is useful for protocol debugging but can be verbose; no filtering logic is present here.
