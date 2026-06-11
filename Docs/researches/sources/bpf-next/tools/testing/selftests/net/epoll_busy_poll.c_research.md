# Research: sources/bpf-next/tools/testing/selftests/net/epoll_busy_poll.c

Source group: `group-004640-5bf168eb5524`
Grouped report: `Docs/researches/groups/group-004640-5bf168eb5524_research.md`

## `sources/bpf-next/tools/testing/selftests/net/epoll_busy_poll.c`
- Purpose: kselftest-harness validation of epoll busy-poll ioctls and parameter semantics.
- Important symbols: compatibility `epoll_params` block; `FIXTURE(invalid_fd)` checks `ENOTTY` on non-epoll FDs; `FIXTURE(epoll_busy_poll)` owns the epoll FD and process capabilities; tests cover default reads, invalid writes, valid write/readback, permission gating for oversized budgets, and invalid ioctl numbers.
- Dependencies/integration: depends on `kselftest_harness.h`, `libcap`, and kernel support for `EPIOCSPARAMS`/`EPIOCGPARAMS`.
- Risks/study notes: capability tests deliberately mutate the process effective `CAP_NET_ADMIN` set mid-test; invalid-pointer probes use a hardcoded bogus address; this file is narrower than `busy_poller.c` and only verifies ioctl API behavior, not actual packet polling.
