# Research: sources/bpf-next/include/trace/events/iscsi.h

Source group: `group-003857-88679f10e845`
Grouped report: `Docs/researches/groups/group-003857-88679f10e845_research.md`

## `sources/bpf-next/include/trace/events/iscsi.h`
- Purpose: trace wrapper for formatted iSCSI debug/error messages across connection, session, EH, TCP, and transport paths.
- Important symbols: helper declaration `iscsi_dbg_trace(...)`, event class `iscsi_log_msg`, and multiple `DEFINE_EVENT` instantiations like `iscsi_dbg_conn`, `iscsi_dbg_eh`, `iscsi_dbg_tcp`.
- Dependencies/integration: uses `__vstring` to render `va_format` arguments into the trace buffer and records `dev_name(dev)`.
- Risk/study note: this is string-log transport, not structured protocol tracing; message format stability depends on producer call sites, not this header.
