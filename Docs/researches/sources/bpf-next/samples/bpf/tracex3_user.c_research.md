# Research: sources/bpf-next/samples/bpf/tracex3_user.c

Source group: `group-004179-41e9019cf651`
Grouped report: `Docs/researches/groups/group-004179-41e9019cf651_research.md`

## `sources/bpf-next/samples/bpf/tracex3_user.c`
- Purpose: interactive heatmap printer for the block-latency sample.
- Key pieces: clears `lat_map`, periodically sums per-CPU counters across `SLOTS`, prints either ANSI-color blocks or text symbols, and supports `-a` for full range plus `-t` for text-only mode.
- Integration/risk/study notes: expects `argv[0].bpf.o` and attaches every program in the object; it loops forever with `sleep(2)` and no signal handling; the user-side logic only consumes `lat_map`, leaving start-time map maintenance entirely to the kernel program.
