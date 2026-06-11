# Research: sources/bpf-next/tools/perf/dlfilters/dlfilter-show-cycles.c

Source group: `group-004446-da14f08ab823`
Grouped report: `Docs/researches/groups/group-004446-da14f08ab823_research.md`

## `sources/bpf-next/tools/perf/dlfilters/dlfilter-show-cycles.c`
Purpose: example/perf dlfilter plugin that prepends accumulated cycle counts and deltas to each printed sample line.

Important symbols/configuration:
- `cycles[MAX_CPU][MAX_ENTRY]` and `cycles_rpt` track per-CPU totals and last-reported values.
- Fallback hash table `table[TABLESZ]` tracks per-thread counts when CPU is unavailable.
- `event_entry()` classifies events into instruction, branch, or other buckets by event-name prefix.
- `filter_event_early()` accumulates counts from `sample->cyc_cnt`; `filter_event()` prints current totals/deltas.

Dependencies:
- Public plugin ABI header `perf/perf_dlfilter.h`.
- Standard C I/O/string APIs.

Integration role:
- Shared object loaded by `perf --dlfilter`; demonstrates both early and normal filter hooks and the sample ABI.

Risks:
- Fixed `MAX_CPU=4096` and fixed-size open-addressed thread table; thread count is capped at `TABLEMAX`.
- Classification is simple prefix matching; event naming changes affect bucket selection.
- Global mutable state means process-wide, non-reentrant behavior.

Study notes:
- Useful minimal example of stateful dlfilter behavior without using symbol-resolution helpers.
