# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_setattr_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_setattr_test.c`
Purpose: verify pidfs objects reject normal file-metadata mutation and execution. The fixture creates a child in new user/pid namespaces, then tests `fchown`, `fchmod`, and `execveat(..., AT_EMPTY_PATH)` against the pidfd, expecting `EOPNOTSUPP` or `EACCES`. Depends on `pidfd.h` helpers such as `create_child()` and the kselftest harness macros; the main study point is that pidfds are intentionally non-regular file descriptors with limited VFS behavior.
