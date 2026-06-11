# Research: sources/bpf-next/fs/nfsd/trace.h

Source group: `group-003622-50e999d86499`
Grouped report: `Docs/researches/groups/group-003622-50e999d86499_research.md`

## `sources/bpf-next/fs/nfsd/trace.h`
Purpose: central tracepoint definition file for `fs/nfsd`, covering RPC/XDR errors, compound execution, filehandle verification, exports, I/O, stateids, sessions, callbacks, control-plane writes, copy/offload, filecache, and VFS-facing operations. It uses the Linux tracepoint DSL (`TRACE_EVENT`, `DECLARE_EVENT_CLASS`, `DEFINE_EVENT`) plus helper macros like `NFSD_TRACE_PROC_CALL_FIELDS/ASSIGNMENTS` to normalize common request metadata such as netns inode, XID, and socket endpoints.

Important symbols/configuration: reusable event classes (`nfsd_xdr_err_class`, `nfsd_io_class`, `nfsd_err_class`, `nfsd_stateid_class`, `nfsd_cb_class`, `nfsd_copy_class`, etc.), symbolic printers (`show_nfsd_may_flags`, `show_fs_file_type`, `show_nf_flags`, `show_nfsd_authflavor`, `show_nfsd_cb_opcode`), and `TRACE_DEFINE_ENUM` registrations for userspace-friendly decoding. It pulls in many NFSD internals (`export.h`, `nfsfh.h`, `xdr4.h`, `state.h`, `filecache.h`, `vfs.h`, `cache.h`) so trace payloads mirror real server state structures.

Dependencies/integration: this file is the observability surface for the code in `vfs.c`, state/callback handling, duplicate reply cache, filecache, and NFSv4 compound/session logic. The event naming aligns with function-level paths such as `trace_nfsd_vfs_lookup`, `trace_nfsd_read_*`, `trace_nfsd_write_*`, and callback/session lifecycle events.

Risks: trace payload collection dereferences live kernel objects and must stay lock-safe; several events defensively avoid this with conditions, copies, or comments like “avoid seqlock inside TP_fast_assign”. Event schemas are effectively ABI for tracing userspace, so field or print-format changes are compatibility-sensitive. There are many NULL-sensitive paths; some events guard them, but readers should watch for assumptions like valid `rqstp->rq_xprt`, `fhp->fh_dentry`, or callback session presence.

Study notes: group the file mentally by subsystem rather than reading top-to-bottom: request/XDR, filehandle/export, I/O/filecache, state/session, callbacks, ctl writes, copy/offload, VFS ops, pNFS. The VFS tracepoints near the end map directly onto `vfs.c` entrypoints and are the easiest bridge between tracing and execution flow.
