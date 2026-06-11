# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_sk_storage_helpers.c

Source group: `group-004591-3e18fb07c721`
Grouped report: `Docs/researches/groups/group-004591-3e18fb07c721_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/bpf_iter_bpf_sk_storage_helpers.c`
Combines three iterator surfaces around socket local storage: deleting storage in `iter/bpf_sk_storage_map`, populating storage from `iter/task_file` using `bpf_sock_from_file()`, and negating stored TGIDs in `iter/tcp`. Role is helper interoperability coverage across iterator types.
