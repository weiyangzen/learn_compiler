# Research: sources/bpf-next/fs/smb/server/connection.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/connection.h`
- Purpose: primary connection and transport data model plus connection state helpers.
- Important symbols: connection state enum values, `struct ksmbd_conn_stats`, `struct ksmbd_conn`, `struct ksmbd_conn_ops`, `struct ksmbd_transport_ops`, `struct ksmbd_transport`, inline status getters/setters, transport timeout macros.
- Dependencies: kernel socket/networking headers, Unicode/NLS, workqueues, `smb_common.h`, `ksmbd_work.h`.
- Integration role: central shared header tying protocol handlers, transports, session tables, preauth state, auth negotiation, credits, and refcounted release work together.
- Risks: `struct ksmbd_conn` is large and cross-cutting; many subsystems reach into its fields directly. The comment labels `status` handling as a hack tied to incomplete multi-session support, so state semantics are fragile.
- Study notes: note the distinct counters `req_running`, `r_count`, and `refcnt`; they serve different purposes. `binding`, `cipher_type`, `signing_algorithm`, and `preauth_info` are key SMB 3.x multichannel/security fields.
