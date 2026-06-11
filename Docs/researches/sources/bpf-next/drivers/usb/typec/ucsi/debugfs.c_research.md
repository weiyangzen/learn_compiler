# Research: sources/bpf-next/drivers/usb/typec/ucsi/debugfs.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/debugfs.c`
- **Purpose:** Debugfs control/status interface for raw UCSI command experimentation and simple live power telemetry.
- **Important symbols:** `ucsi_cmd()` command dispatcher, `ucsi_resp_show()`, and read-only per-connector metrics `peak_current`, `avg_current`, `vbus_voltage`. Root lifecycle is `ucsi_debugfs_init()/exit()` and per-device `ucsi_debugfs_register()/unregister()`.
- **Dependencies:** `debugfs`, `seq_file`, `usb_debug_root`, and the core `ucsi_send_command()` API.
- **Integration role:** Gives developers a userspace-triggerable path to send selected UCSI commands and inspect the last raw 128-bit response payload cached in `ucsi->debugfs`.
- **Risks:** The interface is intentionally narrow; unsupported commands return `-EOPNOTSUPP`. There is no synchronization beyond whatever `ucsi_send_command()` provides, so concurrent debugfs usage shares one response/status slot per `struct ucsi`.
- **Study notes:** The command whitelist documents which UCSI operations the authors considered safe/useful for manual debugging. Response formatting is raw hex, not decoded fields.
