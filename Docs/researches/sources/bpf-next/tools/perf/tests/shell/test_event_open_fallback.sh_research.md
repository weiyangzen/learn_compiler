# Research: sources/bpf-next/tools/perf/tests/shell/test_event_open_fallback.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_event_open_fallback.sh`
Two focused tests for fallback behavior when event-open precision is too strict. `test_decrease_precise_ip` checks `cycles:P` can fall back if plain `cycles` is supported; `test_decrease_precise_ip_complicated` covers grouped memory-load events. Dependencies are PMU event availability and `perf record`. Integration role is parser/kernel-open fallback coverage, not post-processing. Study note: the script calls `cleanup` even though none is defined here; that is harmless only because shell will error if reached under some modes, so this is a visible maintenance blemish.
