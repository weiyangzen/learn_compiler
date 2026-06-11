# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_nounroll1.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_nounroll1.c`
`strobemeta.h` instantiation with `NO_UNROLL` and `STROBE_MAX_MAPS 13`. Its role is to exercise the metadata reader without LLVM unrolling at a smaller map count, which matters for instruction count and verifier path explosion.
