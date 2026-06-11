# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/connect_force_port.c

Source group: `group-004581-dbbdcbf6ce36`
Grouped report: `Docs/researches/groups/group-004581-dbbdcbf6ce36_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/connect_force_port.c`
- Purpose: tests cgroup connect/getsockname/getpeername hooks that force or rewrite ports for IPv4 and IPv6. `run_test()` opens raw `.bpf.o` files, patches `.bss` initial port, attaches three programs, connects, and verifies socket/local peer ports with `verify_ports()`.
- Dependencies/integration: uses `cgroup_helpers.h`, `network_helpers.h`, and direct libbpf object APIs instead of a skeleton. Risks/study notes: the `type` argument is passed through the top-level but unused in `run_test()`, so coverage currently depends on `connect_to_fd()` behavior rather than type-specific branching in this file.
