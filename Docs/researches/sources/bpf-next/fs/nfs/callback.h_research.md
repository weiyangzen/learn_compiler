# Research: sources/bpf-next/fs/nfs/callback.h

Source group: `group-003608-bc8f955b3c68`
Grouped report: `Docs/researches/groups/group-003608-bc8f955b3c68_research.md`

## `sources/bpf-next/fs/nfs/callback.h`
- Purpose: ABI-facing callback definitions: procedure numbers, buffer sizing, callback argument/result structs, and public callback entry points.
- Important symbols: `NFS4_CALLBACK`, `NFS4_CALLBACK_XDRSIZE`, `NFS4_CALLBACK_BUFSIZE`; `cb_process_state`; per-op structs such as `cb_sequenceargs`, `cb_layoutrecallargs`, `cb_devicenotifyargs`, `cb_notify_lock_args`; callback prototypes like `nfs4_callback_sequence()` and `nfs4_callback_recall()`.
- Dependencies: NFS core types (`nfs_fh`, `nfs4_stateid`, `pnfs_layout_range`, `nfs4_sessionid`) and SUNRPC service types.
- Integration role: shared contract between callback transport setup (`callback.c`), XDR marshal/unmarshal (`callback_xdr.c`), and semantic handlers (`callback_proc.c`).
- Risks: these structs mirror wire operations closely, so field interpretation must stay aligned with RFC semantics; concurrency limits are encoded as compile-time constants (`NFS41_BC_MIN_CALLBACKS`, `NFS41_BC_MAX_CALLBACKS`).
- Study notes: minor-version behavior is visible here: v4.0 uses `cb_ident`, while v4.1+ is session/slot based through `CB_SEQUENCE`.
