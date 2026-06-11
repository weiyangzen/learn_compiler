# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_info_test.c

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_info_test.c`
Purpose: broad coverage for `PIDFD_GET_INFO`, including exit-state transitions, polling semantics, thread-group/thread-specific pidfds, exec takeover, and supported mask reporting. Important symbols: fixture with four baseline children plus many additional per-test children/threads, repeated `struct pidfd_info` inspections, and tests `sigkill_exit`, `sigkill_reaped`, `success_exit`, `success_reaped`, `thread_group`, `thread_group_exec`, `thread_group_exec_thread`, `supported_mask_*`. Dependencies/integration: depends on recent pidfd ioctl semantics, `PIDFD_THREAD`, `P_PIDFD waitid`, thread-specific pidfds surviving/rebinding across exec, and `pidfd_exec_helper`. Risks/study notes: this is one of the densest ABI tests here; it assumes nuanced kernel behavior around thread-group leader replacement and distinguishes “creds still available” from “exit info available” very carefully.
