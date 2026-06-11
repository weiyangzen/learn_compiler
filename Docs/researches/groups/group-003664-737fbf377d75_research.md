## `sources/bpf-next/fs/smb/client/smb1transport.c`
Implements SMB1 request/response transport helpers around MID lifecycle, signing, receive validation, and legacy `TRANSACTION2` multi-response reassembly.

Important symbols and flow:
- `alloc_mid()`, `allocate_mid()`, `cifs_setup_request()`, `cifs_setup_async_request()`: allocate and queue `mid_q_entry`, attach callback/creator metadata, and sign requests via `cifs_sign_rqst()`.
- `SendReceive()`, `SendReceive2()`, `SendReceiveNoRsp()`: thin wrappers that package `kvec`/`smb_rqst` and call `cifs_send_recv()`, with response-buffer ownership handled by `free_rsp_buf()`.
- `cifs_check_receive()`: dumps the SMB, verifies SMB1 signatures when enabled, may force reconnect if verification fails and signing is not mandatory, then maps SMB status via `map_and_check_smb_error()`.
- `check2ndT2()`, `coalesce_t2()`, `cifs_check_trans2()`: detect fragmented `SMB_COM_TRANSACTION2` replies and merge secondary data into the first response while updating `DataCount`, BCC, and PDU length.
- `check_smb_hdr()` and `checkSMB()`: protocol/response sanity checking, RFC1001 length verification, special handling for malformed short error replies and known server quirks.

Dependencies:
- Core CIFS state types from `cifsglob.h`, request/signing helpers from `cifsproto.h`, SMB1/2 protocol headers, mempool/list/spinlock/task APIs, and server reconnect/error mapping helpers.
- Uses global transport state such as `cifs_mid_pool`, `mid_count`, `CIFSMaxBufSize`, and queue locks on `TCP_Server_Info`.

Integration role:
- This is the SMB1 wire-transport validation path used before upper-layer SMB1 operations consume replies. It bridges session state, request signing, MID tracking, and server error translation.

Risks:
- Heavy reliance on manual length arithmetic and in-place buffer mutation in `coalesce_t2()` makes boundary mistakes security-sensitive.
- Some malformed-response paths deliberately tolerate buggy servers; interoperability exceptions can hide protocol inconsistencies.
- `checkSMB()` mixes protocol validation with compatibility workarounds, so behavior changes risk regressions against old servers.

Study notes:
- Follow the lifecycle `allocate_mid` -> `cifs_send_recv` -> `cifs_check_receive` -> `dequeue/release_mid`.
- `TRANSACTION2` handling is SMB1-specific technical debt; compare with SMB2 validation in `smb2misc.c` for modernization differences.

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

## `sources/bpf-next/fs/smb/client/smb2glob.h`
Small shared SMB2 header defining compound-operation identifiers, request-chain flags, and the status-to-POSIX mapping record type.

Important symbols/configuration:
- `enum smb2_compound_ops`: operation IDs consumed by `smb2inode.c:smb2_compound_op()` for open/query/set/unlink/reparse workflows.
- `CHAINED_REQUEST`, `START_OF_CHAIN`, `END_OF_CHAIN`, `RELATED_REQUEST`: bit flags for chained read/request construction.
- `struct status_to_posix_error`: maps one SMB2 NT status to a Linux errno plus printable status string.

Dependencies:
- Kernel integer types only; designed as a low-level contract header shared by SMB2 client modules.

Integration role:
- Provides the common enum/struct ABI between compound-operation orchestration (`smb2inode.c`) and error mapping (`smb2maperror.c`).

Risks:
- Enum ordering is part of an internal protocol between callers and `smb2_compound_op()`. Reordering without audit would silently break switch dispatch.
- `status_string` is a mutable `char *`, not `const char *`, even though table entries are static.

Study notes:
- This file is mostly coordination glue; its meaning becomes clear when read alongside `smb2inode.c` and `smb2maperror.c`.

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

## `sources/bpf-next/fs/smb/client/smb2maperror.c`
Maps SMB2 NT status codes to Linux errnos using a generated sorted table and binary search, with tracing and optional logging.

Important symbols/configuration:
- `smb2_error_map_table[]`: populated by generated include `smb2_mapping_table.c`, expected to be sorted ascending by CPU-endian NT status.
- `cmp_smb2_status()` and `smb2_get_err_map()`: comparator plus `__inline_bsearch()` lookup.
- `map_smb2_to_linux_error()`: main entry point; returns success on zero status, suppresses noisy logging for `STATUS_MORE_PROCESSING_REQUIRED` and `STATUS_END_OF_FILE`, traces both success and error, and falls back to `-EIO` for unmapped codes.
- `smb2_init_maperror()`: init-time verifier that the generated table is sorted.
- KUnit export block under `CONFIG_SMB_KUNIT_TESTS`: exposes lookup/table metadata to tests without making them generally public.

Dependencies:
- SMB2 header definitions, NT status constants, tracing hooks, generated mapping data, and CIFS debug/error helpers.

Integration role:
- Central error-translation layer used after SMB2 replies are validated, ensuring protocol-specific statuses are normalized for Linux callers.

Risks:
- Correctness depends on the generated table remaining sorted and semantically aligned with kernel errno expectations.
- Unknown statuses collapse to `-EIO`, which is safe but loses detail and can hinder diagnosing new server behaviors.

Study notes:
- The generated include is part of the effective source here; table generation quality directly affects runtime semantics.
- The init-time sort check and KUnit hooks show this file is intentionally designed for verifiable lookup behavior.

## `sources/bpf-next/fs/smb/client/smb2maperror_test.c`
KUnit coverage for the SMB2 error-map binary search.

Important symbols and flow:
- `test_cmp_map()`: fetches a mapping through `smb2_get_err_map_test()` and compares status, errno, and status string against the canonical table entry.
- `maperror_test_check_search()`: iterates over the entire exported mapping table and validates every entry is found exactly.
- `maperror_suite`: registers the single KUnit suite `smb2_maperror`.

Dependencies:
- Test-only exports from `smb2maperror.c`, KUnit assertions, and shared `struct status_to_posix_error`.

Integration role:
- Confirms lookup integrity for all generated table entries, effectively testing the binary search contract and export plumbing.

Risks:
- It verifies successful lookup of known entries, but not sort-check failure behavior, unknown-status fallback, or logging/tracing side effects.
- If the generated table has duplicated statuses with different payloads, this test would not necessarily catch semantic ambiguity beyond exact table match.

Study notes:
- This is a narrow but valuable regression test because the production lookup path is table-driven and easy to break with generation changes.

## `sources/bpf-next/fs/smb/client/smb2misc.c`
Mixed SMB2/3 protocol utility layer: frame validation/length calculation, UTF-16 path conversion, lease/oplock break handling, cancelled-command cleanup, and SMB3.1.1 preauth hash updates.

Important symbols and flow:
- Validation/size:
  - `check_smb2_hdr()`, `smb2_check_message()`: validate protocol ID, MID, response direction, structure sizes, command bounds, negotiated-context framing, and tolerated padding/quirks.
  - `smb2_rsp_struct_sizes[]`, `has_smb2_data_area[]`: per-command structural metadata tables.
  - `smb2_get_data_area_len()` and `smb2_calc_size()`: compute variable-area offset/length and overall PDU size.
  - `get_neg_ctxt_len()`: SMB3.11 negotiate-context length accounting.
- Path and lease helpers:
  - `cifs_convert_path_to_utf16()`: strips leading `\` or POSIX `/` before UTF-16 conversion.
  - `smb2_get_lease_state()`: derive requested lease bits from inode oplock/cache flags and mount cache policy.
- Break handling:
  - `smb2_is_valid_oplock_break()`, `smb2_is_valid_lease_break()`, `smb2_tcon_has_lease()`, `smb2_tcon_find_pending_open_lease()`, `smb2_queue_pending_open_break()`: locate matching open files or pending opens, update lease/oplock state, and queue break processing/acks.
- Cancelled command cleanup:
  - `smb2_cancelled_close_fid()`, `__smb2_handle_cancelled_cmd()`, `smb2_handle_cancelled_close()`, `smb2_handle_cancelled_mid()`: asynchronously close server handles leaked by interrupted CREATE/CLOSE flows.
- Security:
  - `smb311_update_preauth_hash()`: updates the SMB3.1.1 preauth SHA-512 transcript hash for NEGOTIATE and relevant SESSION_SETUP packets.

Dependencies:
- Core CIFS session/tcon/open-file lists, SMB2 protocol structs, cached-dir lease support, workqueues, tracing, SHA-512 crypto, and NT status constants.

Integration role:
- This is shared SMB2 infrastructure used by transport, open/create, reconnect, oplock/lease state management, and SMB3 auth negotiation.

Risks:
- Frame-length validation intentionally allows several server quirks; relaxing checks too far can become a parsing/security issue.
- Lease/oplock break handling traverses shared session/tcon/open-file lists under locks and queues async work; lifetime and lock-order bugs would be high impact.
- Cancelled-command cleanup protects against server-handle leaks, so failures here can cause persistent remote resource leaks after interrupted I/O.

Study notes:
- This file is the SMB2 analogue to SMB1 transport validation in `smb1transport.c`, but broader: it also owns lease-break and preauth-hash behavior.
- The tolerated exceptions in `smb2_check_message()` are worth reading carefully; they encode real interoperability knowledge with Windows and macOS servers.
