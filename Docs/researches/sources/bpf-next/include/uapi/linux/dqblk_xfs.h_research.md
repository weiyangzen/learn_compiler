# Research: sources/bpf-next/include/uapi/linux/dqblk_xfs.h

Source group: `group-003869-f5816dcce4f5`
Grouped report: `Docs/researches/groups/group-003869-f5816dcce4f5_research.md`

## `sources/bpf-next/include/uapi/linux/dqblk_xfs.h`
- XFS quota UAPI for `quotactl(2)`: command encodings `Q_X*`, quota-type constants, `fs_disk_quota_t` for per-ID limits/usage, `fs_qfilestat_t`, `fs_quota_stat_t`, and versioned `fs_quota_statv`/`fs_qfilestatv` for subsystem state.
- Important ABI details are the field-mask bits used with `Q_XSETQLIM`, version tags, and 40-bit quota timers split across low fields plus `_hi` bytes (`FS_DQ_BIGTIME`); study the distinction between accounting/enforcement flags and note that padding/versioning are intentional compatibility scaffolding.
