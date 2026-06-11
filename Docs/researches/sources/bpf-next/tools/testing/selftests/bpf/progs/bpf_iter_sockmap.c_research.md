# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_sockmap.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_sockmap.c`
`iter/sockmap` program that counts elements/sockets and mirrors entries from `sockmap`/`sockhash` iteration into destination `dst`, deleting absent sockets. It primarily tests iterator key handling and safe use of copied stack keys with map helpers.
