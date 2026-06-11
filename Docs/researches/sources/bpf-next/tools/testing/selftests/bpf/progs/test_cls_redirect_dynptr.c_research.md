# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect_dynptr.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_cls_redirect_dynptr.c`
Dynptr-based rewrite of the redirect classifier. It mirrors the logic of `test_cls_redirect.c` but uses `bpf_dynptr_from_skb()`, `bpf_dynptr_read()`, `bpf_dynptr_slice_rdwr()`, and `bpf_dynptr_write()` instead of raw pointer walking; this makes it a comparative study in dynptr packet parsing/manipulation patterns and their verifier tradeoffs.
