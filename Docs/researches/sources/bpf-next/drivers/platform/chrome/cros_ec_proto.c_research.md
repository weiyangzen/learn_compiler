# Research: sources/bpf-next/drivers/platform/chrome/cros_ec_proto.c

Source group: `group-003071-909df1dff46b`
Grouped report: `Docs/researches/groups/group-003071-909df1dff46b_research.md`

## `sources/bpf-next/drivers/platform/chrome/cros_ec_proto.c`
- Purpose: core ChromeOS EC protocol helper layer. It prepares request buffers, selects protocol v2 vs v3 transport paths, probes EC capabilities, converts EC status codes to Linux errno, and exposes exported helpers used by the rest of the ChromeOS EC stack.
- Important symbols: `cros_ec_map_error()` maps `EC_RES_*` to errno; `cros_ec_prepare_tx()` dispatches to `prepare_tx()` or `prepare_tx_legacy()`; `cros_ec_cmd_xfer()` is the locked front door for command submission; `cros_ec_cmd_xfer_status()` adds EC-result-to-errno conversion; `cros_ec_query_all()` probes protocol info, MKBP support, host-sleep v1, and wake masks; `cros_ec_get_next_event()` decodes MKBP/legacy event retrieval; `cros_ec_check_features()` lazily caches feature bits.
- Dependencies/configuration: relies on `struct cros_ec_device` callbacks `cmd_xfer`, `pkt_xfer`, and optional `cmd_readmem`; uses protocol structs/constants from `cros_ec_commands.h` and `cros_ec_proto.h`; emits tracepoints via `cros_ec_trace.h`.
- Integration role: this is the common ABI boundary between higher-level EC consumers and bus-specific transports (`spi`, `rpmsg`, others). Sensor, Type-C, sysfs, and feature probing all route through these helpers.
- Risks: many call sites treat a transport return of `0` as “communication succeeded but command payload absent”, which this file often upgrades to `-EPROTO`; protocol-version fallback mutates `ec_dev` state and buffer sizes dynamically; `cros_ec_rwsig_continue()` forcibly sets `proto_version = 3`; host-event wake-mask fallback encodes policy in-driver.
- Study notes: the most important flow is `cros_ec_cmd_xfer()` -> size validation -> `cros_ec_send_command()` -> optional `EC_RES_IN_PROGRESS` polling via `EC_CMD_GET_COMMS_STATUS`. Event handling is split between MKBP (`EC_CMD_GET_NEXT_EVENT`) and legacy keyboard-state reads.
