# Research: sources/bpf-next/net/handshake/handshake-test.c

Source group: `group-004060-7570dae8172b`
Grouped report: `Docs/researches/groups/group-004060-7570dae8172b_research.md`

## `sources/bpf-next/net/handshake/handshake-test.c`
- Purpose: KUnit coverage for handshake request allocation, submission, lookup, cancel, and destroy behavior.
- Important symbols: parametrized `handshake_req_alloc_case()`, submit/cancel tests, `test_destroy_func()`, and `handshake_api_suite`.
- Dependencies/integration: exercises APIs exported from `request.c` / `netlink.c`, creates real TCP sockets with `__sock_create()`, and uses `handshake_pernet()` to manipulate per-net pending limits.
- Risks/study notes: tests validate several lifecycle edge cases, especially that submission failure destroys the request and that cancel behavior differs before accept, after accept, and after completion. Coverage is API-level; it does not simulate real userspace netlink agents.
