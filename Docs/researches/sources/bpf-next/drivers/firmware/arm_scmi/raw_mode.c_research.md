# Research: sources/bpf-next/drivers/firmware/arm_scmi/raw_mode.c

Source group: `group-001290-374a4f6241f2`
Grouped report: `Docs/researches/groups/group-001290-374a4f6241f2_research.md`

## `sources/bpf-next/drivers/firmware/arm_scmi/raw_mode.c`
- Purpose: debug/development-only SCMI raw mode exposing debugfs endpoints for injecting bare SCMI messages and snooping replies, notifications, and RX-path errors.
- Important symbols: queue/buffer/waiter state in `struct scmi_raw_queue`, `struct scmi_raw_mode_info`, `struct scmi_xfer_raw_waiter`, `struct scmi_raw_buffer`, `struct scmi_dbg_raw_data`; major flows are `scmi_xfer_raw_get_init()`, `scmi_do_xfer_raw_start()`, `scmi_xfer_raw_worker()`, `scmi_raw_mode_init()/cleanup()`, `scmi_raw_message_report()`, and `scmi_raw_error_report()`.
- Dependencies/integration/risk/study notes: depends on SCMI core raw hooks from `common.h`, transport descriptors (`scmi_desc` ops), workqueues, xarray per-channel queues, and debugfs. Key risks are queue exhaustion, userspace needing unique sequence tokens to avoid inflight-registration retries, deferred cleanup for timed-out TX, and overwrite-on-full semantics for notifications/errors but not replies.
