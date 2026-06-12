# Research: sources/gcc/gcc/statistics.cc

## Purpose
Implements GCC’s per-pass optimization statistics collection and dumping infrastructure.

## Important APIs/Data Structures
- `statistics_counter` stores an event id, optional histogram bucket value, cumulative count, and the last dumped count.
- `stats_counter_hasher` and `stats_counter_table_type` manage hashtable storage keyed by `(id, val)`.
- Public entry points are `statistics_early_init`, `statistics_init`, `statistics_fini_pass`, `statistics_fini`, `statistics_counter_event`, and `statistics_histogram_event`.
- Global state includes `statistics_hashes`, `statistics_dump_file`, dump flags, and registered dump number.

## Control Flow
Initialization registers and opens a dump stream through GCC’s dump manager. When passes emit events, `statistics_counter_event` or `statistics_histogram_event` look up the current pass’s hashtable, create counters on demand, update counts, and optionally emit per-event detail lines. At pass end, `statistics_fini_pass` prints incremental deltas either to the pass dump file or the global statistics dump and then advances `prev_dumped_count`. Final shutdown optionally prints summary totals for all passes and closes the dump.

## Dependencies
Uses GCC pass infrastructure (`tree-pass.h`, `pass_manager.h`, `context.h`), dump infrastructure, `function.h`, and tree naming helpers for function names.

## Integration Points
Any optimization pass can record numeric or histogram events through the public APIs declared in `statistics.h`. Dump output is keyed by `current_pass->static_pass_number`, so the module integrates tightly with the pass manager’s identity model.

## Risks
This code relies on global mutable state and the presence of `current_pass`, so it is tightly coupled to pass-manager execution context. Counter identity is a string plus integer bucket, which is flexible but easy to misuse if callers vary id spelling or bucket conventions. Memory is intentionally retained until finalization, so extremely noisy instrumentation could grow large.

## Test/Build Signals
There are no embedded selftests. The build-time signal is successful integration with GCC’s dump manager and pass manager; runtime signal comes from generated `.statistics` dumps and optional `TDF_STATS`/`TDF_DETAILS` output.
