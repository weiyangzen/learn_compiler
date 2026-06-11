# Research: sources/bpf-next/drivers/android/binder_trace.h

Source group: `group-001040-f03b16f188da`
Grouped report: `Docs/researches/groups/group-001040-f03b16f188da_research.md`

## `sources/bpf-next/drivers/android/binder_trace.h`
- **Purpose:** C tracepoint definitions for binder operations, transactions, buffers, page/LRU activity, commands/returns, and netlink reporting.
- **Important symbols/config:** `TRACE_EVENT`/`DECLARE_EVENT_CLASS` blocks such as `binder_transaction`, `binder_transaction_fd_send/recv`, `binder_update_page_range`, `binder_netlink_report`.
- **Dependencies:** Binder core structs, tracepoint infrastructure, binder command/return string tables from elsewhere.
- **Integration role:** Canonical tracing ABI consumed by both C binder code and Rust wrappers in `trace.rs`.
- **Risks:** Trace payload fields mirror internal structs directly; struct layout or lifetime mistakes elsewhere can make traces misleading. The Rust wrapper signatures must stay aligned with these declarations.
- **Study notes:** Good file for understanding observable subsystem behavior without reading every call path.
