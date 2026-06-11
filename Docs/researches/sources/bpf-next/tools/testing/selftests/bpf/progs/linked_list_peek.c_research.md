# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list_peek.c

Source group: `group-004593-6b059b8cebd6`
Grouped report: `Docs/researches/groups/group-004593-6b059b8cebd6_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/linked_list_peek.c`
Purpose: tests non-owning `bpf_list_front()`/`bpf_list_back()` peeks. `list_peek()` validates empty and populated behavior under lock and checks first/last keys after pushing 16 nodes; generated negative tests assert either that peeking without holding the head’s lock is invalid or that the returned pointer is a non-owning reference unsuitable for helper/kfunc use. Study note: peek differs from pop because it does not transfer ownership.
