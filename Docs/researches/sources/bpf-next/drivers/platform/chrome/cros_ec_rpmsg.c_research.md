# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_rpmsg.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_rpmsg.c`
- Purpose: RPMSG transport driver for ChromeOS EC, supporting packet protocol only.
- Important symbols: `struct cros_ec_rpmsg` stores the RPMSG endpoint, transfer completion, deferred host-event work, and early-event bookkeeping; `cros_ec_pkt_xfer_rpmsg()` sends prepared packets, waits up to `EC_MSG_TIMEOUT_MS`, validates result/checksum, and copies payload; `cros_ec_rpmsg_callback()` demultiplexes host-command replies vs host events using `HOST_COMMAND_MARK` / `HOST_EVENT_MARK`.
- Dependencies/configuration: plugs into the common EC core via `cros_ec_device_alloc()` and `cros_ec_register()`; depends on RPMSG endpoint APIs and the generic protocol helpers (`cros_ec_prepare_tx()`, `cros_ec_check_result()`).
- Integration role: bus binding for ECs reachable over RPMSG, with deferred event delivery into the core IRQ-thread path via `cros_ec_irq_thread()`.
- Risks: legacy `cmd_xfer` is hard-disabled with `-EINVAL`; timeout is converted to `-EIO`; callback truncates overlong inbound frames to `din_size`; host events arriving before probe completion are reduced to a single pending boolean, not a counted queue.
- Study notes: probe sequence is minimal: allocate EC device, create endpoint, register EC, then replay one pending host event if needed.
