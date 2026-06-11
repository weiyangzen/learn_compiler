# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_l4lb_noinline_dynptr.c

Source group: `group-004596-53895209969d`
Grouped report: `Docs/researches/groups/group-004596-53895209969d_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_l4lb_noinline_dynptr.c`
Dynptr-based variant of the noinline L4LB parser, replacing direct packet pointer arithmetic with `bpf_dynptr_from_skb()`, `bpf_dynptr_slice()`, `bpf_dynptr_slice_rdwr()`, and `bpf_dynptr_write()`. It preserves the same control-plane maps and balancing logic while exercising dynptr packet access. Integration-wise this is the dynptr parsing counterpart to the classic skb parser.
