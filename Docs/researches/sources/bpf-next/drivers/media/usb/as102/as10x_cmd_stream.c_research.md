# Research: sources/bpf-next/drivers/media/usb/as102/as10x_cmd_stream.c

Source group: `group-002243-a08e85a7d42a`
Grouped report: `Docs/researches/groups/group-002243-a08e85a7d42a_research.md`

## `sources/bpf-next/drivers/media/usb/as102/as10x_cmd_stream.c`
- Purpose: AS10x transport-stream control helpers: PID filter add/remove and firmware stream enable/disable.
- Important symbols: `as10x_cmd_add_PID_filter()`, `as10x_cmd_del_PID_filter()`, `as10x_cmd_start_streaming()`, `as10x_cmd_stop_streaming()`.
- Dependencies/integration: used by `as102_drv.c` feed-start/feed-stop logic and optional `ts_auto_disable` behavior.
- Risks: PID filter indices above 15 are forced to `0xFF`, delegating index assignment to firmware. `as10x_cmd_stop_streaming()` uses `int8_t error`, narrower than peers; probably harmless for current negative/zero semantics but inconsistent.
- Study notes: this layer is distinct from USB URB start/stop; both have to align for correct TS flow.
