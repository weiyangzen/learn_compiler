# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_autoreap_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_autoreap_test.c`
Purpose: exercises proposed/modern pidfd-related clone3 flags around autoreaping, no-new-privs inheritance, and pidfd autokill. Important symbols: local fallback flags `CLONE_AUTOREAP`, `CLONE_NNP`, `CLONE_PIDFD_AUTOKILL`, helpers `create_autoreap_child()`, `create_autokill_child()`, `drop_all_caps()`, and many focused `TEST()` cases for validation, signaling, reparenting, multithreading, inheritance, privilege checks, and poll/ioctl observations. Dependencies/integration: leans heavily on `pidfd.h` (`PIDFD_GET_INFO`, `sys_pidfd_*`, `create_child` patterns), `clone3`, `poll`, `prctl`, sockets, pthreads, and wait semantics. Risks/study notes: this is ABI-edge coverage for new kernel features; many tests intentionally skip on `EINVAL`, and exit-code interpretation uses wait-status encoding via `info.exit_code`.
