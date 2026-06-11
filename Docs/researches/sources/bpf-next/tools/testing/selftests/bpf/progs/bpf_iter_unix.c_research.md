# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_unix.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_unix.c`
UNIX-socket iterator that prints refcount/state/type/path, handles abstract names by escaping embedded NULs as `@`, and updates a sockmap to test deadlock safety. Integration role is UNIX iterator formatting plus map-helper interaction under iteration.
