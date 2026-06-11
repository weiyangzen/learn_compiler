# Research: sources/bpf-next/fs/nfsd/nfs4recover.c

Source group: `group-003618-a80d5826ddd2`
Grouped report: `Docs/researches/groups/group-003618-a80d5826ddd2_research.md`

## `sources/bpf-next/fs/nfsd/nfs4recover.c`
- **Purpose:** Implements persistent client recovery tracking for NFSv4 grace/reclaim handling, with multiple backends: modern `nfsdcld` rpc_pipefs upcalls, older `nfsdcld` protocol variants, legacy recovery-directory tracking, and UMH-based `nfsdcltrack`.
- **Important symbols/configuration:** `struct nfsd4_client_tracking_ops` abstracts backend operations; `nfsd4_cld_tracking_ops`, `_v0`, and `_v2` select pipe protocol/version; `CONFIG_NFSD_LEGACY_CLIENT_TRACKING` enables directory/UMH fallbacks; module params include `cltrack_prog` and `cltrack_legacy_disable`; legacy directory path is `user_recovery_dirname`.
- **Legacy mode:** Client names are MD5-hashed into directory names (`nfs4_make_rec_clidname()`), stored under the recovery dir, loaded into reclaim tables at startup, and purged after grace. The code temporarily overrides creds to root for filesystem mutation.
- **nfsdcld pipe mode:** `cld_net` owns an rpc_pipefs pipe and a list of in-flight `cld_upcall`s keyed by xid. Upcalls use `rpc_queue_upcall`, downcalls match by xid, and protocol version negotiation (`Cld_GetVersion`) switches between v1 and v2 message layouts, with v2 optionally including a SHA-256 hash of the client principal.
- **Integration role:** `nfsd4_client_tracking_init()` chooses and initializes the tracking backend; exported wrappers `nfsd4_client_record_create/remove/check()` and `nfsd4_record_grace_done()` let the rest of NFSD treat tracking generically. `register_cld_notifier()` hooks rpc_pipefs mount/unmount events so the pipe remains visible across rpc_pipefs lifecycle changes.
- **Dependencies:** Uses per-net `nfsd_net` reclaim tables and grace state, rpc_pipefs/sunrpc interfaces, crypto helpers (`md5`, `sha256`), filesystem operations, usermode helper infrastructure, and client credential fields.
- **Risks:** Backend selection and fallback behavior are complex, especially across containers and partial userspace support; pipe upcall/downcall matching must handle `-EAGAIN` and `-EINPROGRESS` correctly; legacy compatibility paths mix hashed names and unhashed reclaim records; filesystem-based tracking depends on privileged credential overrides and persistent storage health.
- **Study notes:** Read `nfsd4_client_tracking_init()` first to understand backend selection, then compare `nfsd4_cld_*` with the legacy/UMH backends to see how the same create/check/remove/grace lifecycle is implemented across mechanisms.
