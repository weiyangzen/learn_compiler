# Research: sources/bpf-next/tools/testing/selftests/pidfd/pidfd_test.c

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/pidfd/pidfd_test.c`
Purpose: cover pidfd signaling and readiness semantics, including self-signaling, signaling exited or recycled PIDs, and polling behavior around thread-group leader exit and exec in non-leader threads. Important symbols include `pidfd_clone()`, `send_signal()`, `have_pidfd_send_signal`, `PIDFD_MAX_DEFAULT`, and the epoll-based `poll_pidfd()`. It integrates with `pidfd.h` wrappers and `kselftest.h`; study notes are that several tests are timing-sensitive, namespace-sensitive, and intentionally probe pid reuse edge cases rather than only the happy path.
