# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_dynptr.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_dynptr.c`
- Purpose/integration: dynptr-based rewrite of the XDP tunnel sample, exercising `bpf_dynptr_from_xdp`, slice, slice_rdwr, and write helpers on packet data.
- Key symbols/deps/risks: same map setup as `test_xdp.c`, but `handle_ipv4/6()` use stack buffers and dynptr slices for reads/writes, including explicit `bpf_dynptr_write()` when a writable slice falls back to a stack copy. Good study contrast against direct packet-pointer style.
