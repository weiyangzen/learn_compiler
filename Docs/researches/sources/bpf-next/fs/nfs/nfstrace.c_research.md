# Research: sources/bpf-next/fs/nfs/nfstrace.c

Source group: `group-003614-cde3434e5fcc`
Grouped report: `Docs/researches/groups/group-003614-cde3434e5fcc_research.md`

## `sources/bpf-next/fs/nfs/nfstrace.c`
Purpose: instantiates and exports NFS tracepoints declared in `nfstrace.h`.

Important symbols/configuration:
- `#define CREATE_TRACE_POINTS` before including `nfstrace.h` causes the tracepoint definitions to be emitted here.
- `EXPORT_TRACEPOINT_SYMBOL_GPL(...)` exports `nfs_fsync_enter`, `nfs_fsync_exit`, `nfs_xdr_status`, and `nfs_xdr_bad_filehandle` for GPL modules.

Dependencies/integration role:
- Minimal wrapper around the generated tracepoint infrastructure; depends on `nfstrace.h` and NFS/internal headers for event declarations and types.
- Supports observability for the NFS client, especially XDR/protocol diagnostics referenced from `nfs4xdr.c` via `trace_nfs4_xdr_status` and `trace_nfs4_xdr_bad_operation`/`bad_filehandle`.

Risks:
- Little local logic; main risk is ABI/trace schema drift if event declarations in `nfstrace.h` change.
- Because tracepoints are exported, changes can affect external tracing or GPL modules that subscribe to them.

Study notes:
- This file is intentionally tiny; the real content is in `nfstrace.h`.
- Its presence shows tracepoints are treated as part of the NFS client’s diagnostic surface, not just internal debug helpers.
