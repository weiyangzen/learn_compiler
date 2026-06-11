# Research: sources/bpf-next/drivers/usb/typec/ucsi/trace.c

Source group: `group-003465-ffb0b8871b85`
Grouped report: `Docs/researches/groups/group-003465-ffb0b8871b85_research.md`

## `sources/bpf-next/drivers/usb/typec/ucsi/trace.c`
- **Purpose:** Tracepoint instantiation plus string tables for UCSI commands and recipients.
- **Important symbols:** `ucsi_cmd_strs[]`, `ucsi_cmd_str()`, `ucsi_recipient_strs[]`, and `ucsi_recipient_str()`.
- **Dependencies:** `ucsi.h`, `trace.h`, and kernel tracepoint generation.
- **Integration role:** Supplies readable command/recipient names used by the trace events declared in `trace.h`.
- **Risks:** Command string coverage is partial; unknown or newly added commands collapse to `"Unknown command"`.
- **Study notes:** This is the lookup companion to the event schema in `trace.h`; useful when inspecting `trace_ucsi_run_command` output.
