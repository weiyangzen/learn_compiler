# Research: sources/bpf-next/arch/microblaze/kernel/stacktrace.c

Source group: `group-000765-5678e6f48dc8`
Grouped report: `Docs/researches/groups/group-000765-5678e6f48dc8_research.md`

## `sources/bpf-next/arch/microblaze/kernel/stacktrace.c`
Thin generic stacktrace wrappers over `microblaze_unwind()`. It integrates with the Linux stacktrace API and exports task/current trace capture; the only notable study note is the deliberate `trace->skip += 2` helper-frame adjustment.
