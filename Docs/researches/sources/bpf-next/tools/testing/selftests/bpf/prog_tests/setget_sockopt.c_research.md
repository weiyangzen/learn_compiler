# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/setget_sockopt.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/setget_sockopt.c`
- Purpose: integration test for cgroup sockopt and sockops programs observing/modifying TCP/UDP socket lifecycle, bind device behavior, KTLS state callbacks, and a nonstandard getsockopt path.
- Key symbols/config: creates a fresh netns with loopback/veth setup, joins cgroup `/setget-sockopt-test`, loads `setget_sockopt`, sets RO-data `veth`/`veth_ifindex`, attaches `skops_sockopt` and `socket_post_create`, then runs `test_tcp`, `test_udp`, `test_ktls`, and `test_nonstandard_opt`.
- Dependencies/integration: `cgroup_helpers.h`, `network_helpers.h`, `<linux/tls.h>`, system `ip` commands via `system()`, cgroup attach APIs, socket helpers.
- Risks/study notes: strongly environment-dependent because it shells out to `ip`; KTLS checks assume TLS ULP support. BSS counters reflect many callback sites and are the main assertions.
