# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_mul.c

Source group: `group-004600-03f7ba09ea27`
Grouped report: `Docs/researches/groups/group-004600-03f7ba09ea27_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/verifier_mul.c`
Focused verifier arithmetic precision test for multiplication on uncertain values. The single `fentry` program `mul_precise` constructs a tnum-like value from `bpf_get_prandom_u32()`, multiplies by 3, masks with 4, and expects the masked bit to stay provably zero. Integration role is abstract-multiplication precision coverage; a regression would over-approximate the product and make the unreachable branch appear possible.
