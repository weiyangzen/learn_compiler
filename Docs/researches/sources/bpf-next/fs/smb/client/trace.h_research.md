# Research: sources/bpf-next/fs/smb/client/trace.h

Source group: `group-003667-13c604b80dd5`
Grouped report: `Docs/researches/groups/group-003667-13c604b80dd5_research.md`

## `sources/bpf-next/fs/smb/client/trace.h`
- Purpose: defines the CIFS/SMB client tracepoint surface using the kernel tracepoint DSL. It centralizes event classes and concrete events for I/O, locking, opens, compound ops, credits, reconnects, leases, auth, and protocol/error diagnostics.
- Important symbols/configuration: `TRACE_SYSTEM cifs`; enum families built via macro tables (`smb_eio_traces`, `smb3_rw_credits_traces`, `smb3_tcon_ref_traces`); `TRACE_DEFINE_ENUM` exports enum values to userspace; many `DECLARE_EVENT_CLASS` + `DEFINE_EVENT` pairs reduce duplication. `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE trace` enable trace codegen through `<trace/define_trace.h>`.
- Dependencies: kernel tracing headers plus SMB client types referenced in payloads (`TCP_Server_Info`, `cifs_ses`, sockaddr storage, lease/session/tree/file identifiers). It also depends on protocol constants such as `CIFS_SPNEGO_UPCALL_VERSION` and auth/upcall enums.
- Integration role: all runtime tracing in the SMB client can use these generated `trace_smb3_*`/`trace_cifs_*` hooks. `transport.c` visibly consumes `trace_smb3_slow_rsp`, `trace_smb3_partial_send_reconnect`, and credit-related events.
- Risks: trace ABI is effectively user-visible once tools/scripts depend on it, so field order/format strings matter. There are visible formatting inconsistencies worth checking: `smb_eio_trace_tx_too_long` maps to string `"sr_too_long"`, and both copy-range `TP_printk` formats print `target_fid` where the label says `source fid`, which looks like a trace-only correctness bug.
- Study notes: the file is a good map of subsystem behavior. The enum-backed symbolic tracepoints (`smb3_eio`, `smb3_rw_credits`, `smb3_tcon_ref`) are especially useful because they compress many call sites into structured reason codes.
