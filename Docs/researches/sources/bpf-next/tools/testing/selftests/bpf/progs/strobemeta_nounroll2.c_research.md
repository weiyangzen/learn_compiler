# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_nounroll2.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_nounroll2.c`
Same non-unrolled Strobelight variant, but with `STROBE_MAX_MAPS 30`. This specifically stresses larger loop bounds and payload accounting while keeping the shared implementation unchanged.
