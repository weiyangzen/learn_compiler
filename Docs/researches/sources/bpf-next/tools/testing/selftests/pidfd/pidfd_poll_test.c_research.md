# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_poll_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_poll_test.c`
Purpose: stress pidfd death-notification readiness by repeatedly forking a child, opening its pidfd, killing it, and waiting for `poll(POLLIN)`. Important pieces are the global `timeout` set from `SIGALRM`, optional iteration count from argv, and the `sys_pidfd_open` / `sys_pidfd_send_signal` wrappers from `pidfd.h`. Integration is a plain kselftest (`kselftest.h`) regression for pidfd poll semantics; risks are signal-state leakage (`timeout` is never reset inside the loop), heavy process churn, and sensitivity to transient `fork()` `EAGAIN`.
