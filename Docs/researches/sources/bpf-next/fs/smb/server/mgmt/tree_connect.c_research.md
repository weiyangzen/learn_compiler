# Research: sources/bpf-next/fs/smb/server/mgmt/tree_connect.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/tree_connect.c`
- Purpose: establish, track, look up, and tear down SMB tree connections (share mounts within a session).
- Important symbols: `ksmbd_tree_conn_connect()`, `ksmbd_tree_connect_put()`, `ksmbd_tree_conn_disconnect()`, `ksmbd_tree_conn_lookup()`, `ksmbd_tree_conn_session_logoff()`.
- Dependencies: share config cache, user/session state, userspace IPC tree-connect authorization, xarray storage, stats counters.
- Integration role: turns an SMB TREE_CONNECT request into a kernel tree object bound to a session and share configuration.
- Risks: tree connect state transitions (`TREE_NEW`, `TREE_CONNECTED`, `TREE_DISCONNECTED`) gate lookup visibility. Error paths must release acquired tree IDs and share refs correctly. Share config refresh on `KSMBD_TREE_CONN_FLAG_UPDATE` is a subtle live-reload path.
- Study notes: connection flags come from userspace policy, not just kernel-local checks. Lookup only returns fully connected trees and increments refcount atomically.
