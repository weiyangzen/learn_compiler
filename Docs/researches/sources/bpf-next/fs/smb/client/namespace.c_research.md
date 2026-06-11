# Research: sources/bpf-next/fs/smb/client/namespace.c

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/namespace.c`
- Purpose: automount handling for SMB junction/DFS traversal.
- Important symbols/config: `cifs_build_devname()`, `automount_fullpath()`, `fs_context_set_ids()`, `cifs_do_automount()`, `cifs_d_automount()`, and the delayed expiry worker `cifs_expire_automounts()`.
- Dependencies: VFS automount/mount-expiry APIs, `fs_context` duplication/parsing helpers, current SMB mount context (`smb3_fs_context`), and session password sync via `smb3_sync_session_ctx_passwords()`.
- Integration role: when a directory is marked `S_AUTOMOUNT` by metadata/reparse handling, this file builds the submount context and performs the actual follow-up mount.
- Risks/study notes: automount correctness depends on preserving DFS/root-session credentials and reconstructing the right full path, especially for nested DFS mounts where `origin_fullpath` is prepended manually.
