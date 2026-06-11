# Research: sources/bpf-next/tools/testing/selftests/filesystems/epoll/epoll_wakeup_test.c

Source group: `group-004615-ee7883a0c04e`
Grouped report: `Docs/researches/groups/group-004615-ee7883a0c04e_research.md`

## `sources/bpf-next/tools/testing/selftests/filesystems/epoll/epoll_wakeup_test.c`
Purpose: very large regression matrix for epoll readiness/wakeup semantics across level-triggered vs edge-triggered monitoring, nested epoll graphs, poll-on-epoll interactions, multi-threaded waiters, race cases, and `epoll_pwait2`.

Important symbols/configuration: shared context `struct epoll_mtcontext`; helper waiters/emitters (`waiter_entry*`, `emitter_entry*`, `kill_timeout()`); direct syscall wrapper `sys_epoll_pwait2()`. Tests `epoll1` through `epoll64` systematically vary graph shape and waiting primitive. Later tests target specific races: `epoll59`, `epoll60`, `epoll61`, `epoll62`, `epoll63`, `epoll64`.

Dependencies/integration: `epoll`, `poll`, `socketpair`, `eventfd`, pthreads, signals, and kselftest harness. This is a behavioral ABI suite for epoll event propagation and missed-wakeup regressions.

Risks/study notes: some helper code ignores write return values beyond basic calls and uses busy-wait loops/`usleep`, so tests are timing-sensitive by design. The ASCII-art diagrams above each test are the primary map of intended topology; reading those first is the fastest way to navigate the file.
