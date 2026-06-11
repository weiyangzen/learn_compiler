# Research: sources/bpf-next/tools/testing/selftests/bpf/progs/summarization_freplace.c

Source group: `group-004595-813f9a620550`
Grouped report: `Docs/researches/groups/group-004595-813f9a620550_research.md`

## `sources/bpf-next/tools/testing/selftests/bpf/progs/summarization_freplace.c`
Freplace stubs that mirror the helper effects modeled in `summarization.c`: some change packet data, some might sleep, others do neither. This file provides replacement targets so summary propagation can be checked across freplace attachments.
