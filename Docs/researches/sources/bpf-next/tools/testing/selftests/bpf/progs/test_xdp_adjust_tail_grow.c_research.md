# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_grow.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_grow.c`
- Purpose/integration: XDP tail-growth test that chooses growth offset from packet length to hit multiple buffer-layout and page-size edge cases.
- Key symbols/deps/risks: `bpf_xdp_get_buff_len()`, architecture-specific `tailroom`, and `_xdp_adjust_tail_grow()`. Offsets intentionally include too-large values for failure cases; returning `XDP_TX` versus `XDP_DROP` is the main observable.
