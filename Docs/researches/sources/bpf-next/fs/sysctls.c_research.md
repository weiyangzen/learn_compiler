# Research: sources/bpf-next/fs/sysctls.c

Source group: `group-003674-51232196758d`
Grouped report: `Docs/researches/groups/group-003674-51232196758d_research.md`

## `sources/bpf-next/fs/sysctls.c`
- Purpose: registers shared `/proc/sys/fs/*` sysctls for overflow UID/GID handling.
- Important symbols: `fs_shared_sysctls[]` defines `overflowuid` and `overflowgid` with `proc_dointvec_minmax`; `init_fs_sysctls()` registers under `"fs"` using `register_sysctl_init`.
- Dependencies: global `fs_overflowuid/fs_overflowgid`, sysctl core, early initcall framework.
- Integration role: exposes VFS-wide compatibility knobs used when old UID/GID ranges overflow.
- Risks: minimal; bounds are enforced via `SYSCTL_ZERO` and `SYSCTL_MAXOLDUID`.
- Study notes: this file is configuration plumbing, not filesystem logic.
