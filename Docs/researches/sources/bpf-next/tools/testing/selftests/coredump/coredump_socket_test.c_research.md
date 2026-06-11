# Research: sources/bpf-next/tools/testing/selftests/coredump/coredump_socket_test.c

Source group: `group-004608-68bb70c93ffc`
Grouped report: `Docs/researches/groups/group-004608-68bb70c93ffc_research.md`

## `sources/bpf-next/tools/testing/selftests/coredump/coredump_socket_test.c`
Purpose: tests the simpler socket coredump mode (`@pattern`) plus pidfd metadata for true kernel coredumps versus ordinary userspace socket clients. Important symbols: `TEST_F(coredump, socket)`, `socket_detect_userspace_client`, `socket_enoent`, `socket_no_listener`, signal/code checks, and invalid core-pattern path validation. Dependencies: `coredump_test.h`, pidfd helpers, writable `core_pattern`, AF_UNIX sockets, and crashing children. Integration role: covers legacy/simple socket routing behavior, ensuring kernel only marks actual crashing tasks as coredumped and rejects unsafe/invalid socket paths. Risks: global `core_pattern` mutation and filesystem side effects in `/tmp`; detection logic depends on `SO_PEERPIDFD` and pidfd info support. Study notes: `socket_detect_userspace_client` is notable because it proves the server-side pidfd metadata can distinguish an arbitrary client connection from an actual kernel-initiated coredump stream.
