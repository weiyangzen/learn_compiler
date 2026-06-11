# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/socket_cookie_prog.c

Source group: `group-004594-3c28e4e9a933`
Grouped report: `Docs/researches/groups/group-004594-3c28e4e9a933_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/socket_cookie_prog.c`
Purpose: verify socket cookie stability across multiple hook types during connect. `set_cookie()` creates socket storage with `cookie_key` and low nibble marker, `update_cookie_sockops()` ORs in `local_port << 8` if the cookie matches, and `update_cookie_tracing()` ORs in `0xF0` from an fexit hook. Integration role is cross-context cookie-consistency coverage.
