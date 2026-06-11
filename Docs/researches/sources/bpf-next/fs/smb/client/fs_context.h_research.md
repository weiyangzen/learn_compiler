# Research: sources/bpf-next/fs/smb/client/fs_context.h

Source group: `group-003661-5d321b492582`
Grouped report: `Docs/researches/groups/group-003661-5d321b492582_research.md`

## `sources/bpf-next/fs/smb/client/fs_context.h`
Purpose: shared definitions for SMB/CIFS mount-context parsing and negotiation. It declares option enums, `struct smb3_fs_context`, helper macros, cleanup/duplication APIs, mount locking, and rsize/wsize negotiation helpers.

Important symbols and configuration:
- `struct smb3_fs_context`: the complete parsed mount policy/state container. It holds credentials, UNC/source strings, dialect tables, address info, mount booleans, cache mode, locking mode, size knobs, multichannel state, reparse/symlink policy, DFS state, and sensitive password fields.
- Option enums: `enum cifs_param`, `enum smb_version`, security/cache/reparse/symlink/upcall enums. These must stay aligned with the parser tables in `fs_context.c`.
- `cifs_errorf()`: dual-reporting macro to fs_context errors and CIFS debug logs.
- Alignment helpers: `cifs_io_align()`, `CIFS_ALIGN_RSIZE/WSIZE/BSIZE`; these normalize user-provided sizes to page multiples.
- `cifs_symlink_type()`: runtime resolution of effective symlink mode based on explicit setting plus negotiated POSIX/reparse capabilities.
- Mount serialization: `cifs_mount_mutex`, `cifs_mount_lock()`, `cifs_mount_unlock()`.
- Negotiation helpers: `cifs_negotiate_rsize()`, `cifs_negotiate_wsize()`, `cifs_negotiate_iosize()` combine server-advertised maxima with user-specified limits.

Dependencies:
- Pulls in `cifsglob.h`, parser headers, and relies on protocol tables and CIFS types defined elsewhere.
- Used by both mount-time code (`fs_context.c`) and runtime I/O code (`file.c`) for context fields and size negotiation.

Integration role:
- This header defines the contract between mount parsing and the rest of the SMB client. `file.c` directly uses `ctx->rsize`, `ctx->wsize`, `ctx->closetimeo`, mount flags derived from these booleans, and negotiation helpers.
- The field layout also matters for duplication and cleanup routines; comments explicitly warn to keep duplication and cleanup in sync.

Risks:
- The struct mixes plain bools, bitfields, pointers, and negotiated state; duplication/cleanup bugs can leak sensitive data or double-free strings.
- Enum drift between this header and parser tables would silently misparse mount options.
- `cifs_io_align()` rounds misaligned sizes down to page boundaries with a warning; callers need to understand that invalid small values normalize rather than always fail.

Study notes:
- Read this as the schema for `fs_context.c`.
- The most operationally important fields for data-path behavior are `direct_io`, `strict_io`, `cache_ro`, `cache_rw`, `closetimeo`, `rsize`, `wsize`, `multichannel`, `max_channels`, `fsc`, and the locking/symlink booleans.
- The negotiation helpers are small but important: they enforce page-size granularity and user/server limit interplay.
