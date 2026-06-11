# Research: sources/bpf-next/include/linux/lsm/selinux.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lsm/selinux.h`
- Purpose: tiny property carrier for SELinux secids.
- Important symbols: `struct lsm_prop_selinux` with conditional `u32 secid`.
- Dependencies/integration: enabled only under `CONFIG_SECURITY_SELINUX`.
- Risks/study notes: purely structural; presence is compile-time-config dependent.
