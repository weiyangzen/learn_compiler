# Research: sources/bpf-next/fs/smb/client/cifssmb.c

Source group: `group-003659-6b439a67acc3`
Grouped report: `Docs/researches/groups/group-003659-6b439a67acc3_research.md`

## `sources/bpf-next/fs/smb/client/cifssmb.c`
- Purpose: main SMB1/CIFS PDU construction and request/response handling layer for the Linux SMB client. It assembles headers, negotiates/authenticates, reconnects sessions/tree connects, and implements a large set of SMB1 operations: open/read/write/lock, transact2 queries/sets, directory search, DFS referrals, reparse/FSCTL-style operations, POSIX extensions, ACLs, xattrs, and filesystem info.
- Important symbols/configuration:
  - `protocols[]`, `CIFS_NUM_PROT`: dialect list for negotiate, gated by `CONFIG_CIFS_POSIX`.
  - `cifs_reconnect_tcon()`: central reconnect gate; checks `tcon/ses/server` state, serializes session recovery, redoes negotiate/session/tree connect, and returns `-EAGAIN` for handle-based ops so callers reopen/reacquire FIDs.
  - `small_smb_init()`, `smb_init()`, `smb_init_no_reconnect()`, `smb_init_nttransact()`: shared request-buffer/header setup helpers.
  - `validate_t2()` and `validate_ntransact()`: defensive size/offset validation for `TRANSACTION2` and NT transact replies.
  - Core entrypoints include `CIFSSMBNegotiate`, `CIFSTCon`, `CIFS_open`/`SMBLegacyOpen`, `CIFSSMBRead`/`Write`/`Write2`, async `cifs_async_readv`/`writev`, `CIFSFindFirst`/`Next`/`Close`, path/file info queries and setters, POSIX ACL/xattr helpers, and reparse-point helpers.
  - Feature-gated blocks: `CONFIG_CIFS_POSIX`, `CONFIG_FS_POSIX_ACL`, `CONFIG_CIFS_XATTR`; includes DFS-related headers when `CONFIG_CIFS_DFS_UPCALL` is enabled.
- Dependencies:
  - Internal CIFS/SMB1 headers (`cifsglob.h`, `cifsproto.h`, `smb1proto.h`, `cifs_unicode.h`, `cifsacl.h`, `smbdirect.h`, etc.) provide wire structs, capability bits, helpers, and send/receive primitives.
  - Uses kernel VFS/netfs infrastructure (`struct inode`, `dentry`, `file_lock`, `netfs_inode`, tracepoints, task I/O accounting).
  - Heavily relies on `SendReceive*`, buffer allocators (`cifs_buf_get`, `cifs_small_buf_get`), endian helpers, and string conversion helpers.
- Integration role:
  - This is the SMB1 wire-format boundary between higher-level CIFS inode/file/superblock code and the server.
  - Async read/write callbacks integrate with the newer `netfs` subrequest model and CIFS credit accounting even though the file is otherwise SMB1-heavy.
  - Reconnect and retry semantics here shape how upper layers handle stale sessions/FIDs.
- Risks:
  - Large, repetitive manual offset/`ByteCount`/length arithmetic makes transact2 and NT transact paths easy to break.
  - Retry behavior is subtle: path-based calls often loop on `-EAGAIN`, but handle-based calls intentionally return it to force reopen/reset by callers.
  - Validation is present but uneven; many operations still depend on careful server reply sizes and exact layout assumptions.
  - Mixed legacy/server-quirk paths (`SMBLegacyOpen`, old QFS/QPath info, many `BB FIXME` comments) suggest compatibility-driven complexity and maintenance risk.
- Study notes:
  - Read this file by pattern, not linearly: init helper -> request field fill -> `SendReceive*` -> response validation -> stats/retry.
  - Distinguish path-based operations from handle-based ones; that split explains most reconnect behavior.
  - The transact2 family (`*_QPI_*`, `*_SPI_*`, `*_SFI_*`, `*_QFSI_*`) is the dominant encoding pattern for metadata/control operations.
