# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_devmap_tailcall.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_devmap_tailcall.c`
- Purpose/integration: XDP devmap tail-call test with statically initialized `PROG_ARRAY`.
- Key symbols/deps/risks: `xdp_devmap()` returns `ctx->egress_ifindex`; `xdp_map` is initialized with that program; `xdp_entry()` tail-calls slot `0` and falls back to `0` if the tail call does not happen. This is mostly about loader support for typed prog-array initializers.
