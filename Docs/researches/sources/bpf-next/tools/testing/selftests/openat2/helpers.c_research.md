# Research: sources/bpf-next/tools/testing/selftests/openat2/helpers.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/openat2/helpers.c`
Purpose: shared syscall and path-comparison support for the openat2 tests. Important symbols: `raw_openat2`, `sys_openat2`, `sys_openat`, `sys_renameat2`, `touchat`, `fdreadlink`, `fdequal`, and constructor `init()` which sets global `openat2_supported`. Dependencies/integration: uses `syscall(__NR_openat2/__NR_renameat2)`, `/proc/self/fd`, `helpers.h` macros like `E_asprintf` and `E_readlink`, and kselftest fatal-exit helpers. Risks/study notes: wrappers normalize failures as negative errno values instead of `-1/errno`, so callers must not mix these APIs with libc-style error handling.
