# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_trace.h

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_trace.h`
- Purpose: tracepoint declarations for EC request lifecycle.
- Important symbols: `TRACE_EVENT(cros_ec_request_start)` records version, passthrough offset, command, and I/O sizes; `TRACE_EVENT(cros_ec_request_done)` adds EC result and transport return value.
- Dependencies/configuration: uses symbolic printers `EC_CMDS` and `EC_RESULT` supplied by `cros_ec_trace.c`; computes “offset” and base command by dividing/modding with `EC_CMD_PASSTHRU_OFFSET(CROS_EC_DEV_PD_INDEX)`.
- Integration role: observability for all callers using `cros_ec_xfer_command()` in the protocol core.
- Risks: the `TP_printk` format for `retval` uses `%u` even though the stored field type is `int`, so negative errno values will print awkwardly as unsigned.
- Study notes: the split between raw passthrough offset and base command is useful when debugging PD passthrough traffic.
