# Research: sources/bpf-next/fs/quota/Kconfig

Source group: `group-003654-7c32b4f5f79d`
Grouped report: `Docs/researches/groups/group-003654-7c32b4f5f79d_research.md`

## `sources/bpf-next/fs/quota/Kconfig`
- Purpose: declares the generic quota subsystem, optional user-visible reporting, debug checks, and supported on-disk quota formats.
- Important symbols/config: `QUOTA`, `QUOTA_NETLINK_INTERFACE`, `QUOTA_DEBUG`, hidden `QUOTA_TREE`, format modules `QFMT_V1` and `QFMT_V2`, hidden `QUOTACTL`.
- Dependencies: `QUOTA_NETLINK_INTERFACE` needs `NET`; `QFMT_V2` selects `QUOTA_TREE`.
- Integration role: build-time switchboard for the quota subtree, separating generic control from specific on-disk formats.
- Risks: `PRINT_QUOTA_WARNING` is marked obsolete and `BROKEN`; kernel/userspace expectations vary by format choice.
- Study notes: the hidden `QUOTACTL` symbol is important because other code may depend on quota-control support even when full quota accounting is not selected.
