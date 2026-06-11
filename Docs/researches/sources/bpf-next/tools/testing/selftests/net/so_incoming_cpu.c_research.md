# Research: sources/bpf-next/tools/testing/selftests/net/so_incoming_cpu.c

Source group: `group-004653-273ea32d8979`
Grouped report: `Docs/researches/groups/group-004653-273ea32d8979_research.md`

## `sources/bpf-next/tools/testing/selftests/net/so_incoming_cpu.c`
- Purpose: kselftest harness for `SO_INCOMING_CPU` with `SO_REUSEPORT` listener groups, checking that connections land on the CPU-designated listening socket.
- Important symbols/configuration: fixture allocates one server per CPU (`get_nprocs()`); variants cover when the socket option is set (`BEFORE_REUSEPORT`, `BEFORE_LISTEN`, `AFTER_LISTEN`, `AFTER_ALL_LISTEN`); clients pin their own CPU with `sched_setaffinity()` before connecting; accepted sockets are validated via `getsockopt(SO_INCOMING_CPU)`.
- Dependencies/integration: uses `kselftest_harness.h`, `unshare(CLONE_NEWNET)`, `ip link set lo up`, and writable `/proc/sys/net/ipv4/*` sysctls.
- Risks/study notes: scales with CPU count and available ephemeral ports; assumes loopback SYN processing follows current thread affinity closely enough to drive reuseport selection; failures can come from scheduler or namespace setup, not only socket option logic.
