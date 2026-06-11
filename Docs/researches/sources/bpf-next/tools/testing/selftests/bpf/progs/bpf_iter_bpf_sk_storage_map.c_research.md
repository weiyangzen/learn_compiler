# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_sk_storage_map.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_sk_storage_map.c`
`iter/bpf_sk_storage_map` test that reads/writes values, counts IPv6 sockets, and includes an intentional OOB write variant `oob_write_bpf_sk_storage_map`. Integration role is both positive iterator mutation coverage and negative verifier/bounds testing.
