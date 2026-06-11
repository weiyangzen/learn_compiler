# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd.h

Source group: `group-004658-05f06d9faf78`
Grouped report: `Docs/researches/groups/group-004658-05f06d9faf78_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd.h`
Purpose: central compatibility and helper header for pidfd selftests. Important symbols/configuration: fallback syscall numbers and flags (`__NR_pidfd_open`, `PIDFD_NONBLOCK`, `PIDFD_THREAD`, `FD_PIDFS_ROOT`), `struct pidfd_info` and `PIDFD_GET_INFO`/namespace ioctls, helper syscalls (`sys_pidfd_open`, `sys_pidfd_send_signal`, `sys_pidfd_getfd`, `sys_execveat`, `create_child`), and robust `wait_for_pid` / `read_nointr` / `write_nointr`. Dependencies/integration: includes `kselftest.h` and `clone3_selftests.h`, explicitly undefines conflicting scheduler macros, and serves as the local ABI contract for all pidfd tests shown here. Risks/study notes: this file carries a lot of fallback UAPI, so kernel/header drift is a primary maintenance risk; tests often key off these local constants.
