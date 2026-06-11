# Research: sources/bpf-next/tools/include/nolibc/sched.h

Source group: `group-004420-ce0109cfa5ce`
Grouped report: `Docs/researches/groups/group-004420-ce0109cfa5ce_research.md`

## `sources/bpf-next/tools/include/nolibc/sched.h`
Purpose: wrappers for namespace/scheduler-related syscalls not already in generic `sys.h`.

Important symbols/configuration: `_sys_setns`, `setns`, `_sys_unshare`, `unshare`.

Dependencies/integration: includes `<linux/sched.h>` and `sys.h`.

Risks/study notes: narrow scope; no scheduling policy APIs here.
