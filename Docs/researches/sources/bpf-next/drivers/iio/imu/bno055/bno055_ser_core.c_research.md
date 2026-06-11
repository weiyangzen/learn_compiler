# Research: sources/bpf-next/drivers/iio/imu/bno055/bno055_ser_core.c

Source group: `group-001948-d09da5f5fedc`
Grouped report: `Docs/researches/groups/group-001948-d09da5f5fedc_research.md`

## `sources/bpf-next/drivers/iio/imu/bno055/bno055_ser_core.c`
- Purpose: UART/serdev transport layer for BNO055, implementing the chip’s packetized register protocol and a retrying RX/TX state machine.
- Important symbols: `struct bno055_ser_priv` tracks expected response type, response buffer, RX FSM state, stale-command handling, and command completion. `bno055_ser_send_cmd()` wraps retries/timeouts; `bno055_ser_receive_buf()` parses `0xEE` error/status and `0xBB` read-response packets and feeds `bno055_ser_handle_rx()`.
- Dependencies/integration: uses `serdev`, `completion`, `mutex`, local tracepoints from `bno055_ser_trace.h`, and hands a custom regmap bus into `bno055_probe(..., false)`. The comments document why serial transport forces `sw_reset = false`.
- Risks/study notes: the implementation is dominated by hardware workarounds: 2-byte chunked TX with 2–3 ms gaps, retries on `STATUS_FAIL`, and stale command recovery after interrupted waits. This is the main file to read for protocol robustness and race handling.
