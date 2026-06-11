# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/strobemeta.c`
Thin configuration wrapper for the shared Strobelight metadata implementation in `strobemeta.h`. It fixes maxima (`STROBE_MAX_*`) and includes the header directly, so its role is to instantiate one specific build variant; the important dependency is the header-driven implementation model.
