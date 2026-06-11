# Research: sources/bpf-next/drivers/usb/typec/ucsi/trace.h

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/trace.h`
- **Purpose:** Defines UCSI trace events for command execution, connector status changes, and altmode registration.
- **Important symbols:** Event classes `ucsi_log_command`, `ucsi_log_connector_status`, `ucsi_log_register_altmode`, and concrete events `ucsi_run_command`, `ucsi_reset_ppm`, `ucsi_connector_change`, `ucsi_register_port`, `ucsi_register_altmode`.
- **Dependencies:** Kernel tracepoint macros, `typec_altmode` definitions, and helper functions from `trace.c`.
- **Integration role:** Adds observability around UCSI command flow and connector/altmode registration without affecting behavior.
- **Risks:** Printed connector status is selective and based on cached connector fields; it is good for flow tracing, not a complete state dump.
- **Study notes:** `port` is logged as `port - 1` in the trace payload, so trace output is zero-based even though connector numbers in the protocol are one-based.
