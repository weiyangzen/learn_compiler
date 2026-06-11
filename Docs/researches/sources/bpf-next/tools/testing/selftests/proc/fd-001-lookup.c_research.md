# Research: sources/bpf-next/tools/testing/selftests/proc/fd-001-lookup.c

Source group: `group-004662-6cfa224705d9`
Grouped report: `Docs/researches/groups/group-004662-6cfa224705d9_research.md`

## `sources/bpf-next/tools/testing/selftests/proc/fd-001-lookup.c`
Purpose: validates `/proc/self/fd/<n>` lookup rules. It cleans the fd table, opens directories at specific fds, then tests valid lookup plus many malformed names (junk prefixes/suffixes, negative/huge numbers) using `lstat`. Dependencies: `proc.h` helpers like `xreaddir`, `xstrtoull`, and Linux procfs semantics. Integration role: correctness test for procfs fd dentry lookup/parsing. Risks/study notes: the cleanup loop assumes all proc fd entries are symlinks except `.`/`..`; it intentionally probes integer-boundary edge cases heavily.
