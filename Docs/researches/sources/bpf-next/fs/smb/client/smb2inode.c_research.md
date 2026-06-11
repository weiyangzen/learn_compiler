# Research: sources/bpf-next/fs/smb/client/smb2inode.c

Source group: `group-003664-737fbf377d75`
Grouped report: `Docs/researches/groups/group-003664-737fbf377d75_research.md`

## `sources/bpf-next/fs/smb/client/smb2inode.c`
Primary SMB2/3 inode/path operation engine. It builds and executes compound request chains for query, mkdir, unlink, rename, set-info, reparse-point, and path-size operations.

Important symbols and flow:
- `reparse_buf_ptr()`, `parse_posix_sids()`, `check_wsl_eas()`: defensive parsers for ioctl/query-info payloads carrying reparse data, POSIX owner/group SIDs, and WSL extended attributes.
- `set_next_compound()` plus `COMP_PID`/`COMP_VID`: prepare related/next-command markers for chained SMB2 requests.
- `smb2_compound_op()`: central dispatcher. It optionally opens a handle, emits operation-specific subrequests based on `enum smb2_compound_ops`, optionally closes, sends with `compound_send_recv()`, parses per-command replies, handles replayable errors, and transfers response buffers to callers when requested.
- `parse_create_response()` and `ea_unsupported()`: classify reparse/symlink create results and detect the “all earlier compound ops succeeded, WSL EA query failed” case.
- Higher-level wrappers:
  - `smb2_query_path_info()`: query file info, with cached-root fast path, fallback from `QUERY_INFO` to `OPEN_QUERY`, and reparse-point follow-up logic.
  - `smb2_mkdir()`, `smb2_mkdir_setinfo()`, `smb2_rmdir()`, `smb2_unlink()`, `smb2_rename_path()`, `smb2_create_hardlink()`, `smb2_set_path_size()`, `smb2_set_file_info()`: VFS-facing helpers expressed in terms of `smb2_compound_op()` or a hand-built open+close compound for delete-on-close.
  - `smb2_create_reparse_inode()` and `smb2_query_reparse_point()`: create/query reparse objects and attach returned metadata.

Dependencies:
- Extensive coupling to CIFS mount/session/open state, cached-directory support, SMB2 protocol builders/frees, replay logic, reparse/symlink helpers, and Linux inode/dentry APIs.

Integration role:
- This is the main SMB2 metadata/path manipulation layer between VFS operations and the lower SMB2 request constructors/transport. It consolidates many formerly separate round trips into compound transactions.

Risks:
- `smb2_compound_op()` is large and stateful: request construction, replay, response parsing, tracing, and buffer ownership all meet here. Small changes can break multiple operations.
- Several paths retry without lease context on `-EINVAL`; that is interoperable but can mask lease-key/path aliasing issues, especially with hardlinks.
- Reparse and WSL EA handling is fragile because it depends on server-specific response layouts and partial fallback rules.

Study notes:
- Read this around the command enum in `smb2glob.h`; the enum is effectively the instruction set for `smb2_compound_op()`.
- Buffer ownership is subtle: `out_iov/out_buftype` callers must free returned buffers unless the function already detached them into `cifs_open_info_data`.
