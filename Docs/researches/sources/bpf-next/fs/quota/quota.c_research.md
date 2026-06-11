# Research: sources/bpf-next/fs/quota/quota.c

Source group: `group-003655-eccf9116b28f`
Grouped report: `Docs/researches/groups/group-003655-eccf9116b28f_research.md`

## `sources/bpf-next/fs/quota/quota.c`
- **Purpose:** Syscall-facing quota control layer used even when full VFS quota support is absent; translates `quotactl`/`quotactl_fd` commands into filesystem quota ops and marshals legacy/XFS-style userspace structs.
- **Important symbols/config:** Permission gate `check_quotactl_permission`; command dispatch `do_quotactl`; syscall entrypoints `SYSCALL_DEFINE4(quotactl)` and `SYSCALL_DEFINE4(quotactl_fd)`. Conversion helpers bridge `if_dqblk`, `qc_dqblk`, `fs_disk_quota`, `fs_quota_stat`, and `qc_state/qc_info`.
- **Dependencies:** Depends on `sb->s_qcop` methods, quota ID helpers (`make_kqid`, `from_kqid`, mapping checks), security hooks, mount/superblock acquisition helpers, compat layout fixups, and generic VFS write/freeze coordination.
- **Integration role:** This is the ABI adapter above `dquot.c` and filesystem quota implementations. It normalizes old quotactl commands, extended XFS-style commands, and per-fd/device-based lookup flows.
- **Risks:** ABI translation is subtle: unit conversions (`qbtos`, `stoqb`, XFS BB conversions), compat alignment fixups, and mixed semantics for type-specific flags. `Q_GETQUOTA` can be write-like because backend acquire may allocate on disk. Freeze/thaw and exclusive `s_umount` handling are correctness-critical.
- **Study notes:** Best read in three passes: command permission logic, userspace struct conversion, then superblock acquisition and locking strategy for `quotactl` vs `quotactl_fd`.
