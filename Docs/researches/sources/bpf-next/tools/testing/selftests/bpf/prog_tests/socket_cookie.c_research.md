# Research: sources/bpf-next/tools/testing/selftests/bpf/prog_tests/socket_cookie.c

Source group: `group-004585-dc1c0ba38155`
Grouped report: `Docs/researches/groups/group-004585-dc1c0ba38155_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/prog_tests/socket_cookie.c`
- Purpose: validates socket-cookie-based map updates across cgroup and tracing hooks.
- Important symbols/configuration: attaches three programs (`set_cookie`, `update_cookie_sockops`, `update_cookie_tracing`), creates a TCP6 connection, reads `socket_cookies` map by client FD, then checks `cookie_value == (local_port << 8) | 0xFF`.
- Dependencies: `socket_cookie_prog.skel.h`, cgroup helpers, `network_helpers.h`, `getsockname`, and map lookup by socket FD.
- Integration role: end-to-end test that BPF programs can derive, persist, and later update values keyed by socket identity/cookie.
- Risks: map content semantics are entirely BPF-defined, so only the final encoded value is visible from this file.
- Study notes: the expected value derives from the client’s assigned local port, not the server port, which is easy to miss.
