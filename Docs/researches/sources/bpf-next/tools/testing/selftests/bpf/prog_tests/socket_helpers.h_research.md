# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/socket_helpers.h

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/socket_helpers.h`
- Purpose: shared helper layer for socket-centric selftests, providing fail-fast syscall wrappers, loopback address constructors, timeout polling, pair creation, and socket-kind introspection.
- Important symbols/configuration: macros like `xsocket`, `xbind`, `xsend`, `xbpf_*`-style failure reporting helpers; `init_addr_loopback*()` constructors; `create_pair()` and `create_socket_pairs()` abstract connected socket creation across AF_INET/AF_INET6/AF_UNIX/AF_VSOCK.
- Dependencies: standard socket APIs, `vm_sockets.h`, `error_at_line`, and selftest `CHECK_FAIL` plumbing assumed from including sources.
- Integration role: foundational utility header used by sockmap and other socket-heavy tests to reduce repetitive error handling and normalize timeouts.
- Risks: macro wrappers hide control flow and can make debugging stack traces less direct; some helpers preserve errno manually while others report immediately.
- Study notes: `take_fd()` plus `__close_fd` cleanup attributes emulate scoped resource management in C and are used heavily in pair-creation paths.
