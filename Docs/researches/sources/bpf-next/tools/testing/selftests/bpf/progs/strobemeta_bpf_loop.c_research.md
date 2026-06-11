# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_bpf_loop.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_bpf_loop.c`
Variant wrapper for `strobemeta.h` that enables `USE_BPF_LOOP`. It tests the same metadata collector under callback-based bounded loops instead of compile-time unrolling; study it together with the header’s `read_var_callback` path to compare verifier behavior.
