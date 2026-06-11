# Research: sources/bpf-next/fs/smb/client/ioctl.c

Source group: `group-003662-bd337b9c4115`
Grouped report: `Docs/researches/groups/group-003662-bd337b9c4115_research.md`

## `sources/bpf-next/fs/smb/client/ioctl.c`
- Purpose: VFS `ioctl` dispatcher for SMB-specific controls plus a few generic flag operations.
- Important symbols/config: `cifs_ioctl()`, `cifs_ioctl_query_info()`, `cifs_ioctl_copychunk()`, `smb_mnt_get_fsinfo()`, `cifs_shutdown()`, `cifs_dump_full_key()`. Commands handled include `FS_IOC_GETFLAGS`, `FS_IOC_SETFLAGS`, `CIFS_QUERY_INFO`, `CIFS_IOC_COPYCHUNK_FILE`, mount/tcon info, snapshot enumeration, notify, shutdown, and key-dump ioctls.
- Dependencies: per-command delegation to `server->ops` hooks (`ioctl_query_info`, `set_integrity`, `enum_snapshots`, `notify`, `set_compression`), user-copy helpers, `mnt_want_write_file()`, and open-file/tlink accessors.
- Integration role: exposes kernel SMB capabilities to userspace tooling without changing the normal VFS path; also surfaces mount/session/share state and administrative controls.
- Risks/study notes: `CIFS_DUMP_KEY`/`CIFS_DUMP_FULL_KEY` are security-sensitive and gated by `CAP_SYS_ADMIN`; review the session lookup/refcount path in `cifs_dump_full_key()`. `cifs_ioctl_copychunk()` explicitly requires source and destination to both be CIFS files by comparing `unlocked_ioctl` to `cifs_ioctl`.
