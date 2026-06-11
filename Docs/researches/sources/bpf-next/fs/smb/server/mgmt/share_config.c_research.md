# Research: sources/bpf-next/fs/smb/server/mgmt/share_config.c

Source group: `group-003668-6eb8fe4f0d6f`
Grouped report: `Docs/researches/groups/group-003668-6eb8fe4f0d6f_research.md`

## `sources/bpf-next/fs/smb/server/mgmt/share_config.c`
- Purpose: fetch, cache, validate, and reference-count per-share configuration returned by userspace IPC.
- Important symbols: `shares_table`, `share_name_hash()`, `kill_share()`, `parse_veto_list()`, `share_config_request()`, `ksmbd_share_config_get()`, `ksmbd_share_veto_filename()`.
- Dependencies: userspace IPC for share config, Unicode/casefold helpers, FS credential override helpers, `kern_path()`, wildcard matching, connection unicode map.
- Integration role: bridges userspace share definitions into kernel-resident cached objects used by tree connect and path validation logic.
- Risks: share-name validation relies on casefolded equality if userspace sends back a name. The cached object owns both path strings and a held `struct path`; cleanup must stay balanced. Updating a stale share (`KSMBD_TREE_CONN_FLAG_UPDATE`) depends on deleting and re-fetching correctly.
- Study notes: veto patterns are stored as NUL-separated strings from userspace payload. Non-pipe shares get path resolution and optional trailing-slash normalization before caching.
