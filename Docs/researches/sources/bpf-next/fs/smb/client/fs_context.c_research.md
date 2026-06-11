# Research: sources/bpf-next/fs/smb/client/fs_context.c

Source group: `group-003661-5d321b492582`
Grouped report: `Docs/researches/groups/group-003661-5d321b492582_research.md`

## `sources/bpf-next/fs/smb/client/fs_context.c`
Purpose: SMB/CIFS mount-context parser and validator for the Linux fs_context API. It translates mount parameters into `struct smb3_fs_context`, validates combinations, supports remount/reconfigure, and computes mount behavior flags.

Important symbols and configuration:
- `smb3_fs_parameters[]`: canonical option schema for the new mount API. It defines accepted keys, argument types, aliases, and ignored legacy options.
- Parsing helpers: `cifs_parse_security_flavors()`, `cifs_parse_upcall_target()`, `cifs_parse_cache_flavor()`, `parse_reparse_flavor()`, `parse_symlink_flavor()`, `cifs_parse_smb_version()`.
- Path helpers: `smb3_parse_devname()`, `cifs_sanitize_prepath()`, `smb3_fs_context_fullpath()` parse `source`/UNC and normalize prefix paths.
- `smb3_handle_conflicting_options()`: resolves multichannel/max-channel interactions and resets the “specified” bookkeeping after use.
- `smb3_fs_context_parse_param()` and `smb3_fs_context_parse_monolithic()`: main parsing entry points for new-style and monolithic mount data.
- `smb3_fs_context_validate()`: final mount-time validation for dialect, UNC, address resolution, implicit `forceuid/forcegid`, etc.
- Remount path: `smb3_reconfigure()`, `smb3_verify_reconfigure_ctx()`, `smb3_sync_session_ctx_passwords()`, `smb3_sync_ses_chan_max()`.
- `smb3_init_fs_context()`: establishes defaults, including secure dialect defaults, strict I/O, POSIX paths enabled, server inode numbers, closetimeo, and multichannel off by default.

Dependencies:
- Consumes enums, helpers, and `struct smb3_fs_context` from `fs_context.h`.
- Depends on CIFS protocol tables like `smb30_operations`, `smb311_values`, security enums, and helpers such as `cifs_convert_address()`, `extract_hostname()`, `cifs_smb3_do_mount()`, `smb3_update_ses_channels()`.
- Interacts with kernel fs_context/LSM parsing, session structures, DFS remount support, and UTS hostname state.

Integration role:
- This file is the policy source for runtime behavior in `file.c` and elsewhere. Parsed booleans and sizes later drive cache mode, direct I/O, locking mode, fscache, signing/sealing, DFS, persistent/resilient handles, RDMA, multichannel, and symlink/reparse behavior.
- `smb3_update_mnt_flags()` is the final bridge from mount context fields to `cifs_sb` bitflags consumed across the client.

Risks:
- Parsing is stateful; “last option wins” behavior plus option aliases and negation handling make conflicts easy to mishandle.
- Remount logic is security-sensitive: password replacement, session reconnect conditions, and channel scaling require strict synchronization with `session_mutex` and `ses_lock`.
- Some invalid combinations fail only after multiple fields are processed, so subtle user-visible behavior depends on parse order.
- Monolithic parsing repairs doubled commas manually; that compatibility logic is easy to regress.

Study notes:
- Start with `smb3_fs_parameters[]`, then read `smb3_fs_context_parse_param()` alongside `struct smb3_fs_context` fields in the header.
- `smb3_reconfigure()` is important because it shows which options are immutable post-mount and how live session state is synchronized.
- `smb3_update_mnt_flags()` is effectively the runtime ABI from mount options to the rest of the client.
