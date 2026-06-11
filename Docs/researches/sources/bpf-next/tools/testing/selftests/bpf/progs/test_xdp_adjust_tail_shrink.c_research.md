# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_shrink.c

Source group: `group-004597-61bb9661a85a`
Grouped report: `Docs/researches/groups/group-004597-61bb9661a85a_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/test_xdp_adjust_tail_shrink.c`
- Purpose/integration: XDP tail-shrink test for linear and non-linear buffers.
- Key symbols/deps/risks: uses initial packet size and, for 9000-byte frames, first payload byte to select shrink amount. The program returns `XDP_DROP` on helper failure or bad marker values, otherwise `XDP_TX`.
