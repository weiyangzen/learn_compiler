# Research: sources/bpf-next/fs/smb/client/smb2file.c

Source group: `group-003664-737fbf377d75`
Grouped report: `Docs/researches/groups/group-003664-737fbf377d75_research.md`

## `sources/bpf-next/fs/smb/client/smb2file.c`
Implements SMB2/3 file-open and lock helpers plus symlink error parsing for create/open responses.

Important symbols and flow:
- `symlink_data()`, `smb2_parse_symlink_response()`, `smb2_fix_symlink_target_type()`: parse `STATUS_STOPPED_ON_SYMLINK` error payloads, validate context layout, convert native symlink targets, and normalize directory-vs-file semantics for non-POSIX mounts.
- `smb2_open_file()`: converts path to UTF-16, opportunistically adds `FILE_READ_ATTRIBUTES`, retries without it on `-EACCES`, handles symlink-stop responses, requests resilient handles with `FSCTL_LMR_REQUEST_RESILIENCY`, and fills `cifs_open_info_data`.
- `smb2_unlock_range()`: walks cached byte-range locks, either drops cached locks locally or batches SMB2 unlock elements through `smb2_lockv()`, restoring state if server unlock fails.
- `smb2_push_mand_fdlocks()` and `smb2_push_mandatory_locks()`: replay mandatory locks from inode/file lock lists after reconnect or reopen scenarios.

Dependencies:
- SMB2 open/ioctl/lock primitives from `smb2proto.h`, mount/session types from CIFS headers, Linux file-lock and inode APIs, and reparse/symlink status definitions from `smb2status.h`/`smbfsctl.h`.

Integration role:
- Sits above transport, turning VFS-level open/unlock/lock-replay operations into SMB2 protocol requests while preserving CIFS client lock bookkeeping and symlink semantics.

Risks:
- Error-context parsing is length-sensitive and easy to get wrong; malformed server error blobs must not escape validation.
- The open retry that toggles `FILE_READ_ATTRIBUTES` changes access masks dynamically; callers must tolerate different server-granted access patterns.
- Lock replay/unlock batching depends on `maxBuf` snapshots taken during reconnect races.

Study notes:
- The symlink path is important: first parse the error response, then optionally reopen with `OPEN_REPARSE_POINT`, then adjust target type.
- Mandatory-lock replay here complements reconnect handling elsewhere; track how `cifsFileInfo` and inode lock lists are populated.
