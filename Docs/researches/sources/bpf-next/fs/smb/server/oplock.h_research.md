# Research: sources/bpf-next/fs/smb/server/oplock.h

Source group: `group-003669-e8e093a8a44a`
Grouped report: `Docs/researches/groups/group-003669-e8e093a8a44a_research.md`

## `sources/bpf-next/fs/smb/server/oplock.h`
- Purpose: declarations and data structures for oplock/lease handling, create-context parsing/building, and durable-handle validation.
- Important symbols: state constants (`OPLOCK_ACK_WAIT`, transition flags), `struct lease_ctx_info`, `struct lease_table`, `struct lease`, `struct oplock_info`, and request/response helper prototypes for lease and durable contexts.
- Dependencies: `smb_common.h` provides SMB constants and types; this header also depends on many opaque ksmbd types (`ksmbd_work`, `ksmbd_file`, `ksmbd_inode`, `ksmbd_user`, `ksmbd_conn`).
- Integration role: the header defines the in-memory state machine objects used by `oplock.c` and by SMB2 open/break handlers elsewhere.
- Risks: `struct oplock_info` is shared across async notification, file close, and open paths; fields like `pending_break`, `breaking_cnt`, and `o_fp` are race-sensitive. The API surface is broad enough that misuse by callers is possible.
- Study notes: use this header as the glossary for the oplock state machine before reading the implementation.
