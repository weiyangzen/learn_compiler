# Research: sources/bpf-next/fs/nfs/nfstrace.h

Source group: `group-003615-57455bf23ef0`
Grouped report: `Docs/researches/groups/group-003615-57455bf23ef0_research.md`

## `sources/bpf-next/fs/nfs/nfstrace.h`
- Purpose: tracepoint definition header for the NFS client. It declares reusable event classes plus concrete `TRACE_EVENT`/`DEFINE_EVENT` instances covering inode validation, lookup/open/create/remove/rename, folio/page I/O, read/write RPC lifecycle, commit/direct I/O, mount parsing, filehandle translation, and XDR decode status.
- Important symbols/configuration: `TRACE_SYSTEM nfs`; formatter helpers `nfs_show_cache_validity`, `nfs_show_nfsi_flags`, `nfs_show_wb_flags`, `nfs_show_direct_req_flags`; event classes such as `nfs_inode_event`, `nfs_inode_event_done`, `nfs_folio_event`, `nfs_page_class`, `nfs_xdr_event`; conditional local-direct-I/O trace family under `#if IS_ENABLED(CONFIG_NFS_LOCALIO)`.
- Dependencies: Linux trace infrastructure via `<linux/tracepoint.h>` and `<trace/define_trace.h>`; inode version helpers from `<linux/iversion.h>`; many NFS/RPC/FS-specific pretty-printers from `<trace/misc/fs.h>`, `<trace/misc/nfs.h>`, `<trace/misc/sunrpc.h>`; relies on NFS core structs/macros like `NFS_I`, `NFS_FILEID`, `nfs_fhandle_hash`, `show_nfs_status`, `show_nfs_stable_how`.
- Integration role: included by NFS implementation files such as `pagelist.c`; trace calls like `trace_nfs_pgio_error(...)` become instrumentation points without changing control flow. This file is part of the trace ABI surface for tooling that subscribes to kernel trace events.
- Risks: format fields must stay aligned with actual struct layouts and semantics; several events normalize negative errno values in slightly different ways (`error < 0 ? -error : 0` vs `__entry->error = -error`), so readers must interpret printed `-__entry->error` carefully; tracepoint naming is broad and stable consumers may depend on it.
- Study notes: read this as a catalog of what the subsystem considers observability boundaries. The repeated event-class patterns map closely to NFS state transitions: cache invalidation, page aggregation, RPC submission/completion, and layout-related fallbacks.
