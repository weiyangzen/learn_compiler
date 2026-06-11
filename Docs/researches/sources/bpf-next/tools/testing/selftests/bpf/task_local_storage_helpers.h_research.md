# Research: sources/bpf-next/tools/testing/selftests/bpf/task_local_storage_helpers.h

Source group: `group-004603-0a7561217914`
Grouped report: `Docs/researches/groups/group-004603-0a7561217914_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/task_local_storage_helpers.h`
- **Purpose:** Small compatibility wrapper for `pidfd_open`.
- **Key symbols/config:** Fallback `__NR_pidfd_open` values and inline `sys_pidfd_open(pid, flags)`.
- **Dependencies/integration/risk notes:** Integration role is cross-arch selftest portability; only alpha gets a custom syscall number here.
