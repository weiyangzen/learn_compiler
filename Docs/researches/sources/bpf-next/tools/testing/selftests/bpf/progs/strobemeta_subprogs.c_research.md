# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_subprogs.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta_subprogs.c`
`strobemeta.h` variant with both `NO_UNROLL` and `SUBPROGS`. It forces key helpers like `calc_location()` and `read_strobe_meta()` to become `__noinline`, so the integration role is validating subprogram splitting and stack/verifier behavior for the same logic.
