# Research: sources/bpf-next/fs/smb/server/mgmt/tree_connect.h

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/tree_connect.h`
- Purpose: tree connection state/type definitions and public management API.
- Important symbols: tree state enum, `struct ksmbd_tree_connect`, `struct ksmbd_tree_conn_status`, `test_tree_conn_flag()`.
- Dependencies: includes `ksmbd_netlink.h` for tree flag values.
- Integration role: shared header between SMB command handlers and tree/session management code.
- Risks: `maximal_access` and `posix_extensions` are stateful per-tree capabilities; they are declared here but populated elsewhere, so callers must not assume defaults imply negotiated support.
- Study notes: refcounting is explicit and independent from session storage ownership.
