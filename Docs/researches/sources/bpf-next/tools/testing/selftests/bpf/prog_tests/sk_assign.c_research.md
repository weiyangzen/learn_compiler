# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_assign.c

Source group: `group-004584-f63e87fa8ca4`
Grouped report: `Docs/researches/groups/group-004584-f63e87fa8ca4_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/sk_assign.c`
- Purpose: end-to-end TC ingress redirection test proving `sk_assign` can redirect to a socket by port or rewritten destination address for IPv4/IPv6 and TCP/UDP.
- Key symbols/config: `configure_stack()` creates a new netns, brings up loopback, installs `clsact`, and loads a `tc` BPF filter; `run_test()` connects a client to `CONNECT_PORT`, writes data, and checks the receiving socket’s local port (`CONNECT_PORT` for accepted TCP sockets, `BIND_PORT` for UDP server socket). Test matrix is encoded in `struct test_sk_cfg`.
- Dependencies/integration: external `tc` tool, `network_helpers.h`, namespace syscalls, pinned map at `/sys/fs/bpf/tc/globals/server_map`, and route setup commands.
- Risks/study notes: depends on external `tc` build flavor (`libbpf` vs legacy) to choose object file name; very integration-heavy and sensitive to host tooling and namespace cleanup.
