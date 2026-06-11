# Research: sources/bpf-next/tools/testing/selftests/proc/proc-2-is-kthread.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/proc-2-is-kthread.c`
Purpose: simple assertion that `/proc/2/status` reports `Kthread:\t1`. Integration role: sanity check for procfs kernel-thread labeling using stable `kthreadd` pid 2. Risks/study notes: hard-coded reliance on pid 2 being `kthreadd` is explicit and documented.
