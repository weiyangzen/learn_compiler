# Research: sources/bpf-next/fs/nfsd/nfs4proc.c

Source group: `group-003618-a80d5826ddd2`
Grouped report: `Docs/researches/groups/group-003618-a80d5826ddd2_research.md`

## `sources/bpf-next/fs/nfsd/nfs4proc.c`
- **Purpose:** Main NFSv4 COMPOUND server implementation. It contains per-op handlers, the op descriptor table, response-size estimators, and the dispatcher that enforces ordering, filehandle/stateid context, replay, and encoding.
- **Important symbols/configuration:** `inter_copy_offload_enable` controls inter-server COPY offload; `nfsd4_ssc_umount_timeout` is relevant when `CONFIG_NFSD_V4_2_INTER_SSC` is enabled; `nfsd_attrmask`/`nfsd41_ex_attrmask` constrain writable attrs; `nfsd4_ops[]` is the central op metadata table; `nfsd_version4` registers NULL and COMPOUND procedures.
- **Core dispatcher:** `nfsd4_proc_compound()` initializes compound state, disables request deferral, checks minor-version support, enforces NFSv4.1 op ordering, iterates ops, validates FH presence/migration state, estimates reply space for non-idempotent ops, invokes op handlers, applies replay handling, encodes results, and updates per-op stats.
- **Major functional areas visible here:** open/create path (`nfsd4_open`, `nfsd4_create_file`, replay/seqid handling), normal VFS-style ops (`GETATTR`, `READ`, `WRITE`, `READDIR`, `SETATTR`, `RENAME`, `REMOVE`, `LINK`, `SECINFO`), NFSv4.2 extras (`CLONE`, `COPY`, `ALLOCATE`, `DEALLOCATE`, `SEEK`, xattrs), and pNFS ops (`GETDEVICEINFO`, `LAYOUTGET`, `LAYOUTCOMMIT`, `LAYOUTRETURN`) under `CONFIG_NFSD_PNFS`.
- **Dependencies:** This file is the integration hub for many subsystems: VFS helpers, idmapping, ACLs, stateid/session handling, pNFS layout backends, copy/offload support, xattr helpers, tracepoints, and per-net NFSD state.
- **Async COPY/offload integration:** It supports both intra-server and inter-server server-side copy, including background copy threads, cancellation, status queries, COPY_NOTIFY state, and callback completion via `CB_OFFLOAD`. Refcounting and list membership (`async_copies`) are managed explicitly.
- **Response sizing layer:** The `nfsd4_*_rsize()` helpers are used before encoding to protect non-idempotent ops from partial-reply situations. Some estimates are conservative or deliberately pessimistic (`GETATTR`, `READ_PLUS`, `LAYOUTGET`).
- **Risks:** This file concentrates protocol edge cases: OPEN replay/creation semantics, grace-period checks, mixed current/save filehandle logic, stateid preprocessing, async copy lifetime management, inter-SSC mount/unmount flow, and op-flag-driven dispatcher behavior. Small mistakes here can become wire-visible protocol bugs.
- **Study notes:** Best entry points are `nfsd4_proc_compound()`, `nfs41_check_op_ordering()`, the `nfsd4_ops[]` table, and then a focused read of one subsystem path such as OPEN or COPY.
