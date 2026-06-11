# Research: sources/bpf-next/fs/smb/server/ksmbd_work.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/ksmbd_work.h`
- Purpose: per-request work structure definition and small buffer-navigation helpers.
- Important symbols: work state enum, `struct aux_read`, `struct ksmbd_work`, inline compound-buffer helpers `ksmbd_resp_buf_next/curr()` and `ksmbd_req_buf_next()`.
- Dependencies: workqueue primitives and forward declarations for connection/session/tree types.
- Integration role: shared request object between receive/dispatch/protocol handlers/writeback paths.
- Risks: buffer-navigation helpers do pointer arithmetic on `void *` plus SMB compound offsets; callers must ensure offsets are valid and response/request buffers are allocated.
- Study notes: the struct mixes transport concerns, compound SMB2 bookkeeping, security context (`saved_cred`), and async cancellation hooks, so it is the main execution context for a request handler.
